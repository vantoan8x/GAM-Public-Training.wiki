### How to use API Core Controller

Controller is an Object use to implement application function, or handle api request, or chat event, or udp/tcp event.

To define a Controller, let follow the Object structure below:

	var UserCtrl = {};
	
	// For Chat Event
	UserCtrl.ChatEvent = "chat-user-event";
	UserCtrl.ChatStart = function(Req, data) {
		// if not define the function ChatStart, the start (if implemented) function will be called.
		// Called when a Chat event "chat-user-event" happened!
		// Req: request information, data is request data.
	};
	
	// For UDP Event
	UserCtrl.UDPEvent = "udp-user-event";
	UserCtrl.UDPStart = function(UDPParam) {
		// if not define the function UDPStart, the start (if implemented) function will be called.
		// Called when a UDP event "udp-user-event" happened!
		// UDPParam: UDP message information.
	};
	
	// For Cached Event
	UserCtrl.CacheEvent = "cache-user-event";
	UserCtrl.CacheStart = function(CacheParam) {
		// if not define the function UDPStart, the start (if implemented) function will be called.
		// Called when a Cache event "cache-user-event" happened!
		// CacheParam: Cache message information.
	};
	
	// For Request API handle function, let define as normal function and have Req param,
	UserCtrl.create = function(Req) {
		// Called when a Request match, and this function invoke in Route pipeline.
		// Req: contains Request information such as: func, body, headers, query, route, method, origin, mongo, redis, url, referHost, origin(req, res, reqPath, userIP, userPort, startDate), ....
	};
	

- Other functions let define new, or using require() to import.