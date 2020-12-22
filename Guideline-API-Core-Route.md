### How to use API Core Route

A Route object file follow the following structure.

    // Define User Route Object.
    var UserRoute = {
        route	: is as string, used define the URL matching route with request URL, can use wildcard * (as prefix, suffix, path component or route ending wildcard) in route component.
        ctrl	: is string, true, or require(), used to define controller linked with this route, core link/include automatically.
        model	: is string, true, or require(), used to define model linked with this route, core link/include automatically.

        // List Method Routes, if you use other method, list it bellow, (as PATCH, HEAD, OPTION, LINK,...)
        POST	:[],
        GET		:[],
        PUT		:[],
        DELETE	:[],

        // The config can be used in controller when server is chat or udp.
        config	: {
            unAuth		: true, // Don't authenticate request.
            unIPAccess	: true, // Don't check IP Access.
            unHandleBody	: true, // Don't handle request Body.
            unParseBody	: true, // Don't parse request Body.
            unStatistic	: true, // Don't statistic request api.
            unCORS		: true, // Don't use CORS for this route, (incase of App Config use CORS).
            unCSRF		: true, // Don't use CSRF for this route, (incase of App Config use CSRF).
            imCORS		: true, // Use CORS for this route, (incase of App Config don't use CORS).
            imCSRF		: true, // Use CSRF for this route, (incase of App Config don't use CSRF).
            imCookie	: true, // Parse cookie sent from request, function setCookie(obj).
            imCompany	: false, // Use company/group user.
            imProject	: false, // Use project/group user.
            imChat		: true, // Import Chat Function, sendMessage.
            imCodec		: true, // Import Codec function, createPassword, comparePassword.
            imCache		: true, // Import Cache function, getKValue, setKValue, uniqueString, getRedisDB, mergeToken, notifyClearCache, refreshDB.
            imShell		: true, // Import shells function, shell(cmd), shellExec(cmd), shellSpawn(cmd).
            imEmit		: true, // Import ioEmit function, ioEmit(eventName, data).
            imBroadcast	: true, // Import chat broadcast function, broadcast(eventName, data).
            imUnzipStream	: true, // Unzip input stream or Request.
            imView		: true, // Import View/Template function, getView(viewName, Data).
            imMail		: true, // Import Mail Function, sendMail(mailData, sendIntact).
            imUDP		: true, // Import UDP sendUDPMessage, send PubSub or UDP normal message.
            imPush		: true, // Import Push Firebase Function, pushMessage(listUsers, data, sendIntact).
            imHTTP		: true, // Import Send HTTP Request Function, downloadRangeData and sendDataSync(method, serverUrl, data, header, callback) using async/await or callback still ok, handleBodyData(config).
            checkMIFs	: [], // Check MIF, Member In Feature.
            checkCMIFs	: [], // Check Company MIF, Member In Company Feature.
            uploadToFile	: true, // Config save request Body to file name headers["file-name"] or query["file-name"].
            formToFile	: true, // Parse and save request form body to file.
            BasicAuth	: true, // Use Basic Authentication.
            BasicExcepts	: ["/icheck/", "/basic/ignore"], // Basic Excepts Route List to be ignore checked.
            BasicExtURL	: "https://gam.com/bscheck/companyId", // Basic External URL, if not set use internal basic authentication.
            BasicExtMethod	: "GET", // Basic External URL
            BasicCompanyIndex	: 1, // Index of Company Id on Route URL.
        },
    }

    // To define route, let push route into every Method keys, like below.
    UserRoute.POST.push([["add"], [
        "A.verifyInput",
        "C.add",
        "A.refactorOutput"
    ]]);
    
    UserRoute.GET.push([[":_id"], [
        "A.verifyInput",
        "A.findById:user",
        "A.refactorOutput"
    ]]);

    UserRoute.PUT.push([[":_id"], [
        "A.verifyInput",
        "A.updateById:user:true",
        "A.refactorOutput"
    ]]);
    
    UserRoute.DELETE.push([[":_id"], [
        "A.verifyInput",
        "A.delById:user",
        "A.refactorOutput"
    ]]);
    
    UserRoute.GET.push([[""], [
        "A.findMany:user",
    	`A.aggregate:user:
    		(@R.obj):
    		(@R.func2("dsa")):
    		({
    			"$match": {
    				"_id" : "@A.ID('123_ID')",
    				"_B"  : "@(123+456 + A.ID('sadsa'))"
    			}
    		})
    	`,
    ]]);

    UserRoute.GET.push([["/api/route/path/full-example"], [
        `<funcLabel>A.functionName(pipeInput) > outputKey: Param1: Param2: subParam31, subParam32`,
        `<funcLabel>A.functionName(pipeInput) > outputKey: Param1: Param2: subParam31, subParam32`
      ], { 
            "key1": "config1"
            "key2": "config2",
            "name": "Name of this PipeLine"
        },
        "pipeLineName_InOtherWay"
    ]);


#### checkMIFs, checkCMIFs:
        checkMIFs		: ["project", "wiki", "project:projectId->wiki,budget,MIF"],
        checkCMIFs		: ["project", "wiki"],

- This config will get project(:projectId) from request, then assign the object -> Req/Param, then check, all done automatically.
- will check,
    - Param 1, 2 in array : "project", "wiki":
        - 1.1. Req.company.feature.project.
        - 1.2. Req.company.feature.wiki, and also will check:
    - Param 3 in array : "project:projectId->wiki,budget,MIF":
        - 3.1. Req.project(:projectId).feature.wiki,
        - 3.2. Req.project(:projectId).feature.budget,
        - 3.3. Check MIF of current request userId in Req.project(:projectId).memberIds.
