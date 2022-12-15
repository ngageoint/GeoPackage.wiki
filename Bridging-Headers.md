<div class="wiki wiki-page">
  <a name="Bridging-Headers"></a>
<h1>Bridging Headers<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/Bridging_Headers#Bridging-Headers" class="wiki-anchor"></a></h1>

<p>Command to get the bridging headers from a top level objective c directory (might have to delete a few):</p>

<p>ls -1 -R | grep ".*\.h" | sed -e 's/^/#import "/' | sed -e 's/$/"/'</p>
</div>