<p>This page documents the steps required to get your iOS artifact into <a href="https://cocoapods.org/" class="external">CocoaPods</a> and <a href="http://cocoadocs.org/" class="external">CocoaDocs</a>.</p>

<h2>Deploy a Library<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/CocoaPods#Deploy-a-Library" class="wiki-anchor"></a></h2>

<p>The guide to deploying a library and adding additional contributors is <a href="https://guides.cocoapods.org/making/getting-setup-with-trunk.html" class="external">here</a></p>

<p>Sign up for an account and validate email address:</p>

<pre>pod trunk register [email]@[address].com 'Your Name' --description='MacBook Pro'
</pre>

<p><strong>Important note</strong> is that you can upload a unique version of a library once.  You can not update the same version of a library.  You must increase the version number to upload again.</p>

<p>It is recommended to run lint on your podspec before deploying to work out any problems:</p>

<p>Locally:<br></p><pre>pod lib lint [name].podspec 
pod lib lint [name].podspec --verbose
pod lib lint [name].podspec --verbose --allow-warnings
pod lib lint [name].podspec --verbose --use-libraries --allow-warnings
</pre><p></p>

<p>From released version:<br></p><pre>pod spec lint [name].podspec 
pod spec lint [name].podspec --verbose
pod spec lint [name].podspec --verbose --allow-warnings
pod spec lint [name].podspec --verbose --use-libraries --allow-warnings
</pre><p></p>

<p>Deploy to trunk:<br></p><pre>pod trunk push [name].podspec
</pre><br>or if you have warnings that are OK:<br><pre>pod trunk push [name].podspec --allow-warnings
</pre><br>or if you need to use static libraries:<br><pre>pod trunk push [name].podspec --use-libraries --allow-warnings
</pre><br>Add another owner / contributor:<br><pre>pod trunk add-owner [pod name] [email]@[address].com
</pre><p></p>
</pre><br>See pod info including owners:<br><pre>pod trunk info [pod name]
</pre><p></p>
</pre><br>List your sessions and pods:<br><pre>pod trunk me
</pre><br>Remove a contributor:<br><pre>pod trunk remove-owner [pod name] [email]@[address].com
</pre><p></p>

<h2>Debugging<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/CocoaPods#Debugging" class="wiki-anchor"></a></h2>

<p>CocoaPods and CocoaDocs seem to take their time to process and update things.  Sometimes they resolve themselves, sometimes there are problems in your podspec that stop the process, and sometimes you have to request they try again.</p>

<p><a href="http://orta.io/rebase/why-cant-i-expand/" class="external">This blog post</a> helps a lot in figuring out what is going wrong.</p>

<p>Validate your CocoaDocs appear here and were successful:<br><a class="external" href="http://cocoadocs.org/docsets/[pod]/">http://cocoadocs.org/docsets/[pod]/</a></p>

<p>Ask CocoaDocs to take another look at your pod:<br><a class="external" href="http://api.cocoadocs.org:4567/redeploy/[pod]/latest">http://api.cocoadocs.org:4567/redeploy/[pod]/latest</a></p>

<p>Check for reported errors:<br><a class="external" href="http://api.cocoadocs.org:4567/error/[pod]/[Version">http://api.cocoadocs.org:4567/error/[pod]/[Version</a>]</p>

<p>Check if the metrics are being reported here:<br><a class="external" href="http://metrics.cocoapods.org/api/v1/pods/[pod">http://metrics.cocoapods.org/api/v1/pods/[pod</a>]</p>

<p>Check if your pod has a page here:<br><a class="external" href="http://cocoapods.org/pods/[pod">http://cocoapods.org/pods/[pod</a>]</p>

<h2>Preview CocoaDocs<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/CocoaPods#Preview-CocoaDocs" class="wiki-anchor"></a></h2>

<p><a href="https://github.com/CocoaPods/cocoadocs.org#previewing-my-library-in-cocoadocs" class="external">Previewing CocoaDocs</a> locally can help to diagnose problems generating docs.</p>

<p>After you have cocoadocs.org cloned and set up:<br></p><pre>bundle exec ./cocoadocs.rb preview [pod] [branch] --verbose
</pre><p></p>

<p>If you want to manually change the podspec and skip retrieving the cocoapods trunk version -</p>

<p>Change your podspec here:<br></p><pre>./cocoadocs.org/activity/cocoadocs_specs/Specs/[pod]/[version]/[pod].podspec.json
</pre><br>And run by skipping fetch specs:<br><pre>bundle exec ./cocoadocs.rb preview [pod] [branch] --verbose --skip-fetch-specs
</pre><p></p>

<a name="iOS-Libraries"></a>
<h2>iOS Libraries<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/CocoaPods#iOS-Libraries" class="wiki-anchor"></a></h2>

Recommended steps for releasing an iOS CocoaPods repository

* Update any dependencies needed in `Podfile` and `<name>.podspec`
* Update `CHANGELOG.md` with release version, URL, date, and changes made
* Update `README.md` with new release version
* Clean the project
   * `rm -rf Pods/`
   * `rm -rf <name>.xcworkspace/`
   * `rm  Podfile.lock`
* Build the project
   * `pod repo update`
   * `pod install`
* Open the project
   * `open <name>.xcworkspace/`
* Verify the project builds with acceptable warnings and run the tests
* Most projects have a `docs/release.txt` file with the following build, test, and release commands
* Verify Xcode command build and tests
   * `xcodebuild -workspace '<name>.xcworkspace' -scheme <name> build`
   * `xcodebuild test -workspace '<name>.xcworkspace' -scheme <name> -destination 'platform=iOS Simulator,name=iPhone 15'`
* Local Lint
   * Objective-C: `pod lib lint <name>.podspec`
   * Swift: `pod lib lint <name>.podspec --swift-version=5 [--use-static-frameworks]`
* Update the doc
   * Remove the existing documentation at `docs/docs/api`
   * Update with the new release version and copy the documentation command
      * Objective-C: `docs/jazzy.txt`
      * Swift: `docs/swift-doc.txt`
   * Run the command from the top level project directory
* Commit all changes to sub branch (such as `develop`)
* Verify GitHub Actions workflows pass for sub branch
* Merge sub branch to `master` branch
* Verify GitHub Actions workflows pass for `master` branch
* Create a new GitHub release for the version using previous versions as a template
* Release Lint
   * Objective-C: `pod spec lint <name>.podspec`
   * Swift: `pod spec lint <name>.podspec --swift-version=5 [--use-static-frameworks]`
* Publish the library
   * Objective-C: `pod trunk push <name>.podspec`
   * Swift: `pod trunk push <name>.podspec --swift-version=5`
* Set up the next version
   * Update the `<name>.podspec` next version
   * Add the next version to `CHANGELOG.md`
   * Commit to `master`
   * Merge `master` down to development branch such as `develop`