If you want to make a script to help you on your tasks, this is where it all begins.

Below you will find the available methods for each type of script. Note that these are the methods to use in any language you choose (except [Zest](https://github.com/mozilla/zest/wiki)).

***
### [ZAP Packages Index](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/index.html?overview-summary.html)
* [Passive Rules](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/org/zaproxy/zap/extension/pscan/PassiveScript.html)
    - Scripts which run as part of the Passive Scanner and can be individually enabled.

* [Active Rules](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/org/zaproxy/zap/extension/ascan/ActiveScript.html)
    - These run as part of the Active Scanner and can be individually enabled

* Script Input Vector

* Fuzz Script

* [Payload](http://zaproxy.googlecode.com/svn/trunk/javadocs/org/zaproxy/zap/extension/multiFuzz/PayloadScript.html)

* [Authentication](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/org/zaproxy/zap/authentication/ScriptBasedAuthenticationMethodType.AuthenticationScript.html)
    - Scripts that are invoked when authentication is performed for a Context. To be used, they need to be selected when configuring the Script-Based Authentication Method for a Context.

* [Proxy](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/org/zaproxy/zap/extension/script/ProxyScript.html)
    - Scripts which these run 'inline', can change every request and response and can be individually enabled. They can also trigger break points.

* Stand Alone 
    - Standalone scripts have no template. They are self contained and are only run when your start them manually.

* [Targeted](https://zaproxy.googlecode.com/svn/tags/2.3.0.1/2.3/javadocs/org/zaproxy/zap/extension/script/TargetedScript.htm)
    - Scripts that invoked with a target URL and are only run when your start them manually.