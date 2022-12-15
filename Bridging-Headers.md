
<p>Command to get the bridging headers from a top level objective c directory (might have to delete a few):</p>

<p>ls -1 -R | grep ".*\.h" | sed -e 's/^/#import "/' | sed -e 's/$/"/'</p>