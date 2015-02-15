#### My notifications don't arrive. How do I find out what went wrong?
Go to the Diagnostics tab in the administration section and look at the `teamcity-server.log` file.

#### I get a `java.security.InvalidAlgorithmParameterException: the trustAnchors parameter must be non-empty` error.
As per [the advice in this issue](https://github.com/PeteGoo/tcSlackBuildNotifier/issues/29) and [this stack overflow post](http://stackoverflow.com/questions/4764611/java-security-invalidalgorithmparameterexception-the-trustanchors-parameter-mus) you must:
```
cd $JAVA_HOME/Contents/Home/jre/lib/security
ln -s /System/Library/Java/Support/CoreDeploy.bundle/Contents/Home/lib/security/cacerts
ln -s /System/Library/Java/Support/Deploy.bundle/Contents/Home/lib/security/blacklist 
ln -s /System/Library/Java/Support/Deploy.bundle/Contents/Home/lib/security/trusted.libraries 
```