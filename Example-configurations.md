Example configurations


1. Watch for "JsonMappingException: Infinite recursion" in java error logs
<pre>
watchfor=/JsonMappingException\: Infinite recursion/
        threshold track_by=$1,type=limit,count=1,seconds=180
        echo
        mail addresses=chirs\@github.com.cy,subject=Infinite recursion on server app01
</pre>

2. Watch for "SEVERE" in java error logs
<pre>
watchfor=/SEVERE/
        threshold track_by=$1,type=limit,count=1,seconds=180
        echo
        mail addresses=chirs\@github.com.cy,subject=SEVERE error on server app01
<pre>