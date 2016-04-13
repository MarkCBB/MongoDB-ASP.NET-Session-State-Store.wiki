Since version v4.0.0 the helper file is not longer provided, but the personalization of the helpers implementation is still possible. This is the workaround to do it:

In case of a full personalization you can implement the interface [MongoSessionStateStore.SessionHelpers.ISessionHelper](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/MongoSessionStateStore/SessionHelpers/ISessionHelper.cs) in your own class.

If you want to personalize only some methods provided in the package you can override only the methods that you need. In this scenario extend the class [MongoSessionStateStore.SessionHelpers.SessionHelper](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/MongoSessionStateStore/SessionHelpers/SessionHelper.cs) and override those methods that you need. All methods of this class are declared as virtual, so you can rewrite every method that you want.

Once you have your own class **you must load only one instance of this class when the application is loaded**. To do that you have to call this provided method: ```System.Web.Mvc.MongoSessionUserHelpersMvc.SetHelper(new <YourPersonalizedClass>());``` You should do it in the ```Application_Start``` event available in [Global.asax.cs](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/TestApplication_PersonalizedHelpers/Global.asax.cs) file.

**Never call this method when the application is running** (for example inside a Controller) because is not thread safe due the following reasons:

* To set helpers is only needed when the application is loaded (main reason).
* To make it thread safe has a cost in performance.
* A thread safe implementation is more complex. 

The solution that test this personalization contains an example of how to do it. Here you'll find two personalized implementations: [one for personalize some methods](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/TestApplication_PersonalizedHelpers/App_Start/SessionHelperStart.cs#L18) and [other one for a full personalization](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/TestApplication_PersonalizedHelpers/App_Start/SessionHelperStart.cs#L28). Here the [implementation of InitSessionHelper](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/TestApplication_PersonalizedHelpers/App_Start/SessionHelperStart.cs#L12) and here the implementation of the [application_start](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/blob/master/TestApplication_PersonalizedHelpers/Global.asax.cs#L22) event that calls the InitSessionHelper.