To get started with Falcor.NET, follow these steps:

1. In your ASP.NET web project, install the _Falcor.Server.Owin_ NuGet package:

   ```
   PM> Install-Package Falcor.Server.Owin -Pre
   ```
2. Create your application router:

   ```cs
   public class HelloWorldRouter : FalcorRouter
   {
       public HelloWorldRouter()
       {
           Get["message"] = async _ =>
           {
               var result = await Task.FromResult(Path("message").Atom("Hello World"));
               return Complete(result);
           };
       }
   }
   ```
3. In your OWIN startup class, configure your Falcor.NET router endpoint:

   ```cs
   public class Startup
   {
       public void Configuration(IAppBuilder app)
       {
           app.UseFalcor("/model.json", routerFactory: config => new HelloWorldRouter());
           ...
       }
   }

   ```