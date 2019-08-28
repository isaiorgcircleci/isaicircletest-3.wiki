## Call API Controllers for PC Side [MEMO LIST]

**DEFINITION**
* Manage operations **inside API Controllers**
* Call API Controllers inside User Controllers to use it’s functions

**ADVANTAGES**
* Centralized coding operations in API
* Lesser duplicate codes

**DISADVANTAGES**
* More codes inside API Controllers
* Have to create **custom pagination**


**TEMPLATE BEFORE**
```
In API
	api/Controller/MemoListController.php::index()
	- SQL queries for api calls
In User
	user/Controller/MemoController.php::index()
	- SQL queries for pc calls
```
**TEMPLATE AFTER**
```
In API
	api/Controller/MemoListController.php::lists()
	- process pc and api calls
		if( call from PC) {
			// process pc calls
		} else {
			// process default api calls
		}
In user
	user/Controller/MemoController.php::index()
	1. Initialize tunnel to api controllers
		myTools::initializeApiTunnel($neededControllers);
	2. Instantiate Controller
		$wordbooks = new MemoListController();
	3. Call functions from api controller
		$response = $wordbooks->index(json_encode($params));
```

***

# [MEMO LIST] Sample Codes Explained

## 1. In PC/User Controller (MemoController.php)
**FILENAME: MemoController.php**

a. List all needed controllers from API Side. Always include `ApiCommonController`
```
	$neededControllers = array(
		'MemoListController',
		'ApiCommonController'
	);
```
b. Prepare needed parameters for the request. `users_api_token` and `nc_terminal_type` are required. Set `nc_terminal_type` to 1. This serves as an identifier that the request is from PC.
```
	$search_term = array_key_exists('search_term', $params) ? $params['search_term'] : '';
	$pager = 1;
	$params = array(
		"users_api_token" => $this->Auth->user('api_token'),
		"pagination" => (int)$pager,
		"nc_terminal_type" => 1,
		"search" => $search_term
	);
```
c. Open Tunnel
```
	myTools::initializeApiTunnel($neededControllers);
```
d. Initialize needed Controller
```
	$memo = new MemoListController();
```
e. Call function from API Controller
```
	$memos = $memo->index(json_encode($params));
```
f. Process data for view
```
	if ($this->request->is('ajax')) { 
		$this->autoRender = false;
		$this->output(1, $response['memos'], $end);
 	} else {
		$this->set('memos',$response['memos']);
		$this->set('search_term', $search_term);
		$this->set('page', $pager);
		$this->set('totalPages', $response['total']);
	}
```

## 2. In API Controller 
**FILENAME: MemoListController.php**

a. Modify function
```
	public function index() { 
	TO
	public function index($params = NULL) {
```
b. Receive data
```
	@$data = json_decode($this->request->input(),true);

	TO

	// get data from pc
	if ($params && isset($params['nc_terminal_type'])) {
		@$data = json_decode($params,true);
	}
	// get data default api call
	else {
		@$data = json_decode($this->request->input(),true);
	}

```
c. Prepare variables for PC and API query
```
	// common variables for pc and api
	$userId = $user['id'];
	$teacherId = isset($data['teacher_id']) ? $data['teacher_id'] : NULL;
	$page = (!empty($data['pagination']) && (int)$data['pagination'] >= 1) ? (int)$data['pagination'] : 1;
	$arrayJoin = array(
		array(
			'type'	=> 'LEFT',
			'table' => 'lesson_onairs_logs',
			'alias' => 'LessonOnairsLog',
			'conditions' => array('LessonOnairsLog.chat_hash = UsersMemo.chat_hash', 'LessonOnairsLog.user_id = UsersMemo.user_id')
		),
		array(
			'type'	=> 'LEFT',
			'table' => 'users',
			'alias' => 'User',
			'conditions' => array('User.id = UsersMemo.user_id')
		),
		array(
			'type'	=> 'LEFT',
			'table' => 'teachers',
			'alias' => 'Teacher',
			'conditions' => array('Teacher.id = LessonOnairsLog.teacher_id')
		)
	);
	$search = $data['search'];
	$restrictedChars = array('/_/','/%/');
	foreach ($restrictedChars as $char) {
		$search = preg_replace($char,'\\'.substr($char,1,1),$search);
	}


	// vars for pc
	// Note that `nc_terminal_type` is the identifier if request is from PC
	if (isset($params['data']['nc_terminal_type']) && $params['data']['nc_terminal_type']) {
		$limit = 30;
		$offset = NULL;
		$fields = array(
			'UsersMemo.id',
			'UsersMemo.user_id',
			'UsersMemo.created',
			'LessonOnairsLog.teacher_id',
			'LessonOnairsLog.created',
			'UsersMemo.memo',
			'Teacher.name',
			'User.nickname',
		);
		$conditions = array(
			'UsersMemo.user_id' => $userId,
			'UsersMemo.memo !=' => null ,
			'UsersMemo.memo !=' => '' ,
		);
		if ($search != '') {
			$conditions['or'] = array(
				"UsersMemo.memo like" => '%'.$search.'%',
				"Teacher.name like" => '%'.$search.'%'
			);
		}
	}
	// vars for api calls
	else {
		$limit = 20;
		$offset = ($page - 1) * $limit;
		$offsetNext = ($page) * $limit;
		$fields = array(
			'UsersMemo.id',
			'UsersMemo.created',
			'UsersMemo.memo',
			'User.nickname',
			'Teacher.name',
			'Teacher.counseling_flg',
		);
		$conditions = array(
			'UsersMemo.user_id'	=>	$userId,
			'UsersMemo.memo <>'	=>	'',
			'UsersMemo.memo LIKE' => '%'.$search.'%'
		);
	}

```
d. Execute Query
```
	$result = $this->UsersMemo->find('all', array(
		'fields' => $fields, 
		'conditions'=> $conditions,
		'limit' => $limit,
		'offset'=> $offset,
		'joins' => $arrayJoin,
		'order' => 'UsersMemo.created DESC'
	));
```
e. Return data to PC and API
```
	// return for PC
	if (isset($data['nc_terminal_type']) && $data['nc_terminal_type']) {
		// get total for custom pagination in PC
		$memosCountAll = $this->UsersMemo->find("count",array(
			"conditions" => $conditions,
			'joins' => $arrayJoin,
			"fields" => array( 'UsersMemo.id' )
		));
		$response['memos'] = $result;
		$response['total'] = $memosCountAll;
		return $response;
	} 
	// process return to api with additional data
	else {

		$hasNext = $this->UsersMemo->useReplica()->find('first',array(
			'conditions' =>  $conditions,
			'offset'	 => $offsetNext
			)
		);
		## additional codes
		$response['memos'] 		= $list;
		$response['has_next'] = $hasNext ? true : false;
	}
	// return for API
	return json_encode($response);
```

## 3. In View - custom pagination
**FILENAME: index.php**
```
	$currentPage = isset($page) ? $page : 1;
	$total = isset($totalPages) ? $totalPages : 0;
	$searchterm = isset($search_term) ? h($search_term) : '';
	$url = '/user/memo/index';
	$params = array(
		'search_term' => $search_term
	);
	
	echo $this->element('custom_paginator', array (
		'paginateURL' => $url,
		'paginationParams' => $params,
		'totalPages' => $total,
		'totalPerPage' => 30,
		'currentPage' => $currentPage

	));
```

***


**PULL REQUEST** (Sample Code: Memo List)

[https://github.com/VJSOL/NativeCamp/pull/9368/files ](https://github.com/VJSOL/NativeCamp/pull/9368/files )
