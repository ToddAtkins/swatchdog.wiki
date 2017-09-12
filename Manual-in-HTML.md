
<ul id="index">
  <li><a href="#NAME">NAME</a></li>
  <li><a href="#SYNOPSIS">SYNOPSIS</a></li>
  <li><a href="#DESCRIPTION">DESCRIPTION</a></li>
  <li><a href="#COMMAND-LINE-OPTIONS">COMMAND LINE OPTIONS</a></li>
  <li><a href="#THE-CONFIGURATION-FILE">THE CONFIGURATION FILE</a></li>
  <li><a href="#SPECIAL-OPTION">SPECIAL OPTION</a></li>
  <li><a href="#FOR-PERL-HACKS-ONLY">FOR PERL HACKS ONLY</a></li>
  <li><a href="#CONFIGURATION-EXAMPLE">CONFIGURATION EXAMPLE</a></li>
  <li><a href="#SEE-ALSO">SEE ALSO</a></li>
  <li><a href="#NOTES">NOTES</a></li>
  <li><a href="#AUTHOR">AUTHOR</a></li>
  <li><a href="#AVAILABILITY">AVAILABILITY</a></li>
  <li><a href="#POD-ERRORS">POD ERRORS</a></li>
</ul>

<h1 id="NAME">NAME</h1>

<p>swatchdog - simple watcher</p>

<h1 id="SYNOPSIS">SYNOPSIS</h1>

<p><b>swatchdog</b> [ <b>--awk-field-syntax</b> ] [ <b>--config-file|-c</b> <i>file</i> ] [ <b>--daemon</b> ] [ <b>--extra-include-dir|-I</b> <i>path</i> ] [ <b>--extra-module|-M</b> <i>module_name</i> ] [ <b>--help|-h</b> ] [ <b>--input-record-separator</b> <i>regex</i> ] [ <b>--old-style-config|-O</b> ] [ <b>--pid-file</b> <i>file</i> ] [ <b>--restart-time|-r</b> <i>time</i> ] [ <b>--script-dir</b> <i>path</i> ] [ <b>--tail-args</b> <i>arguments_for_tail_program</i> ] [ <b>--tail-program-name</b> <i>filename</i> ] [ <b>--version|-V</b> ] [ <b>--use-cpan-file-tail</b> ] [ [ <b>--examine|-f</b> <i>file_to_examine</i> ] | [ <b>--read-pipe|-p</b> <i>program_to_pipe_from</i> ] | [ <b>--tail-file|-t</b> <i>file_to_tail</i> ] ] [ <b>--debug</b> [ <i>level</i> ] ] [ <b>--dump-script</b> <i>filename</i> ]</p>

<h1 id="DESCRIPTION">DESCRIPTION</h1>

<p><b>Swatchdog</b> is designed to monitor system activity. In order for <b>Swatchdog</b> to be useful, it requires a configuration file which contains <i>pattern(s)</i> to look for and <i>action(s)</i> to perform when each pattern is found.</p>

<h1 id="COMMAND-LINE-OPTIONS">COMMAND LINE OPTIONS</h1>

<dl>

<dt id="awk-field-syntax"><b>--awk-field-syntax</b></dt>
<dd>

<p>Use this option only if you want to overide regular expression backreferencing in favor of <b>awk(1)</b> style field referencing. Included for backward compatability.</p>

</dd>
<dt id="config-file--c-filename"><b>--config-file|-c</b> <i>filename</i></dt>
<dd>

<p>Tells <b>swatchdog</b> where to find its configuration file. The default is <i>${HOME}/.swatchdogrc</i>.</p>

</dd>
<dt id="daemon"><b>--daemon</b></dt>
<dd>

<p>This tells <b>swatchdog</b> to run in the background and disassociate itself from any terminal.</p>

</dd>
<dt id="extra-include-dir--I-path"><b>--extra-include-dir|-I</b> <i>path</i></dt>
<dd>

<p>This tells <b>swatchdog</b> where to look for custom <i>action</i> modules.</p>

</dd>
<dt id="extra-module--M-module_name"><b>--extra-module|-M</b> <i>module_name</i></dt>
<dd>

<p>This tells <b>swatchdog</b> what custom <i>action</i> modules to load in.</p>

</dd>
<dt id="help--h"><b>--help|-h</b></dt>
<dd>

<p>Prints usage information and exits.</p>

</dd>
<dt id="input-record-separator-regular_expression"><b>--input-record-separator</b>=<i>regular_expression</i></dt>
<dd>

<p>Tells <b>swatchdog</b> to use <i>regular_expression</i> to delineate the boundary of each input record. The default is a carriage return.</p>

</dd>
<dt id="old-style-config--O"><b>--old-style-config|-O</b></dt>
<dd>

<p>This tells <b>swatchdog</b> that your configuration file is written using the syntax that was abandoned back in the 1990&#39;s.</p>

</dd>
<dt id="pid-file-file"><b>--pid-file</b> <i>file</i></dt>
<dd>

<p>Writes the process ID to <i>file</i>. Useful when running in daemon mode.</p>

</dd>
<dt id="restart-time-hh:mm-am-pm-or--r-hh:mm-am-pm"><b>--restart-time</b>=<i>[+]hh:mm[am|pm]</i> or <b>-r</b> <i>[+]hh:mm[am|pm]</i></dt>
<dd>

<p>Restart at the specified time where <i>hh</i> is hours and <i>mm</i> is minutes. If the am/pm indicator is omitted, then a 24-hour clock is assumed. If the time is preceded by the &quot;+&quot; character, then the restart time will be set to the current time plus the specified time and the am/pm indicator will be ignored.</p>

</dd>
<dt id="script-dir-path-to-directory"><b>--script-dir</b>=<i>/path/to/directory</i></dt>
<dd>

<p>This switch causes the temporary watcher script to be written to a file in the specified directory rather than the user&#39;s home directory. It is highly advised that you do <b>NOT</b> use directories that are writable by others such as /tmp.</p>

</dd>
<dt id="tail-args-arguments_for_tail_program"><b>--tail-args</b> <i>arguments_for_tail_program</i></dt>
<dd>

<p>Pass specific options to the <b>tail(1)</b> program.</p>

</dd>
<dt id="tail-program-name-filename"><b>--tail-program-name</b> <i>filename</i></dt>
<dd>

<p>Runs an alternate <b>tail(1)</b> like program instead of the system default.</p>

</dd>
<dt id="version-or--V"><b>--version</b> or <b>-V</b></dt>
<dd>

<p>Prints version information and exits.</p>

</dd>
<dt id="use-cpan-file-tail"><b>--use-cpan-file-tail</b></dt>
<dd>

<p>Use CPAN&#39;s File::Tail module to read the log file instead of the tail(1) command.</p>

</dd>
</dl>

<p>You may specify only one of the following options:</p>

<dl>

<dt id="tail-file-filename-or--t-filename"><b>--tail-file</b>=<i>filename</i> or <b>-t</b> <i>filename</i></dt>
<dd>

<p>Examine lines of text as they are added to filename.</p>

</dd>
<dt id="read-pipe-command-or--p-command"><b>--read-pipe</b>=<i>command</i> or <b>-p</b> <i>command</i></dt>
<dd>

<p>Examine input piped in from the <i>command</i>.</p>

</dd>
<dt id="examine-filename-or--f-filename"><b>--examine</b>=<i>filename</i> or <b>-f</b> <i>filename</i></dt>
<dd>

<p>Use <i>filename</i> as the file to examine. <b>Swatchdog</b> will do a single pass through the named file.</p>

</dd>
</dl>

<p>The following options are purely for debugging purposes, but are documented here for completeness:</p>

<dl>

<dt id="debug-level"><b>--debug</b>[=<i>level</i>]</dt>
<dd>

<p>Spew out various levels of debugging for swatchdog developers.</p>

</dd>
<dt id="dump-script-filename"><b>--dump-script</b>[=<i>filename</i>]</dt>
<dd>

<p>Instead of running the watcher script after it is generated, it is written to <i>filename</i> or to STDOUT.</p>

</dd>
</dl>

<p>If swatchdog is called with no options, it is the same as typing the command line</p>

<pre><code>        swatchdog --config-file=~/.swatchdogrc --tail-file=/var/log/syslog</code></pre>

<p>or if /var/log/messages exists</p>

<pre><code>        swatchdog --config-file=~/.swatchdogrc --tail-file=/var/log/messages</code></pre>

<h1 id="THE-CONFIGURATION-FILE">THE CONFIGURATION FILE</h1>

<p>The configuration file is used by the <b>swatchdog(8)</b> program to determine what types of expression patterns to look for and what type of action(s) should be taken when a pattern is matched.</p>

<p>Each line should contain a keyword and a, sometimes optional, value for that keyword. The keyword and value are separated by a space or an equal (=) sign.</p>

<dl>

<dt id="watchfor-regex">watchfor regex</p></dt>
<dd>
<p>Followed by one or more action lines (together called a "watchfor block").  Indenting of action lines is optional, but good for readability. By default, no further watchfor/ignore lines are processed (see "continue" below to override this default)
</p>
</dd>

<dt id="ignore-regex">ignore regex</dt>
<dd><p>Ignores this regex.  No further lines in the configuration file are processeed</p>
</dd>

<h4>Actions for the most recent watchfor line:</h4>

<dt id="echo-modes"><b>echo [modes]</b></dt>
<dd>

<p>Echo the matched line. The text mode may be <i>normal</i>, <i>bold</i>, <i>underscore</i>, <i>blink</i>, <i>inverse</i>, <i>black</i>, <i>red</i>, <i>green</i>, <i>yellow</i>, <i>blue</i>, <i>magenta</i>, <i>cyan</i>, <i>white</i>, <i>black_h</i>, <i>red_h</i>, <i>green_h</i>, <i>yellow_h</i>, <i>blue_h</i>, <i>magenta_h</i>, <i>cyan_h</i>, and/or <i>white_h</i>. The <i>_h</i> colors specify a highlighting color. The other colors are assigned to the letters. Some modes may not work on some terminals. <b>Normal</b> is the default.</p>

</dd>
<dt id="bell-N"><b>bell [N]</b></dt>
<dd>

<p>Echo the matched line, and send a bell <i>N</i> times (default = 1).</p>

</dd>

<dt id="exec-command"><b>exec command</b></dt>

<dd>
<p>Execute <i>command</i>. The <i>command</i> may contain variables which are substituted with fields from the matched line. A <i>$N</i> will be replaced by the <i>Nth</i> field in the line. A <i>$0</i> or <i>$*</i> will be replaced by the entire line.</p>
</dd>

<dt id="mail-addresses-address:address:...-subject-your_text_here"><b>mail [addresses=address:address:...][,subject=your_text_here]</b>
</dt>
<dd>

<p>Send <i>mail</i> to <i>address(es)</i> containing the matched lines as they appear (default address is the user who is running the program).   Special characters like "@" need to be escaped with a backslash.</p>

</dd>
<dt id="pipe-command-keep_open"><b>pipe command[,keep_open]</b></dt>
<dd>

<p>Pipe matched lines into <i>command</i>. Use the <b>keep_open</b> option to force the pipe to stay open until a different pipe action is run or until swatchdog exits.</p>

</dd>
<dt id="write-user:user"><b>write [user:user:...]</b></dt>
<dd>

<p>Use <b>write(1)</b> to send matched lines to <i>user(s)</i>.</p>

</dd>
<dt id="throttle-hours:minutes:seconds-key-message-regex-regexE"><b>throttle hours:minutes:seconds,[key=message|regex|&lt;regexE</b>]&gt;</dt>
<dd>

<p>This action has been depreciated. Use <b>threshold</b> instead For example,</p>

<ul>

<p>throttle 15:00,key=&quot;foo&quot;</p>

</ul>

<p>would look like this</p>

<ul>

<p>threshold track_by=&quot;foo&quot;,type=limit,count=1,seconds=900</p>

</ul>

</dd>

<dt id="threshold-track_by-key-type-limit-threshold-both-count-number-seconds-number"><b>threshold track_by=key, type=&lt;limit|threshold|both</b>, count=number, seconds=number&gt;</dt>
<dd>

<p>Thresholding can be done for the complete <b>watchfor</b> block and/or for individual actions. Add &quot;threshold=on&quot; as an option along with the other threshold options when thresholding an individual action.  There is no way to set a default threshold.</p>
<dl>

<dt id="track_by"><b>track_by</b></dt>
<dd>

<p>Optional. The value of this should be something that is unique to the <b>watchfor</b> regular expression. Tip: enclose unique parts of the regular expression in parentheses, then use the sub matches as part of the value (e.g. track_by=&quot;$2:$4&quot;).  If not specified, the whole log line is used.</p>

</dd>
<dt id="type"><b>type</b></dt>
<dd>

<p>There are three types of thresholding. They are as follows:</p>

<dl>

<dt id="limit"><b>limit</b></dt>
<dd>

<p>Perform action(s) for the first &quot;<b>count</b>&quot; matches during the time interval specified by &quot;<b>seconds</b>&quot;, then ignore events (for the current watchfor expression) for the rest of the time interval (kind of like throttle)</p>

</dd>
<dt id="threshold"><b>threshold</b></dt>
<dd>

<p>Perform action(s) on each match <del>for up to</del> <i>after</i> <b>count</b> matches during the time interval specified by <b>seconds</b></p>

</dd>
<dt id="both"><b>both</b></dt>
<dd>

<p>Perform actions(s) once per time interval after &quot;<b>count</b>&quot; matches occur, then ignore additional matches during the time interval specified by &quot;<b>seconds</b>&quot;</p>

</dd>
</dl>

</dd>
</dl>

</dd>
<dt id="continue"><b>continue</b></dt>
<dd>

<p>Use this action to cause <b>swatchdog</b> to continue to try to match other pattern/action groups after it is done with the current pattern/action block.</p>

</dd>
<dt id="quit"><b>quit</b></dt>
<dd>

<p>Use this action to cause <b>swatchdog</b> to clean up and quit immediately.</p>

</dd>
</dl>

<h1 id="SPECIAL-OPTION">SPECIAL OPTION</h1>

<p>The following may be used as an option for any of the above actions except for throttle and threshold.</p>

<dl>

<dt id="when-day_of_week:hour_of_day"><b>when=</b><i>day_of_week:hour_of_day</i></dt>
<dd>

<p>Use this option to specify windows of time and days when the action can be performed. For example:</p>

<ul>

<p>mail=sysad-pager@somehost.somedomain,when=1-6:8-17</p>

</ul>

</dd>
</dl>

<h1 id="FOR-PERL-HACKS-ONLY">FOR PERL HACKS ONLY</h1>

<dl>

<dt id="perlcode-depth-arbitrary_Perl_code"><b>perlcode</b> [<i>depth</i>] arbitrary_Perl_code</dt>
<dd>

<p>This permits you to easily insert random Perl code into your swatchdogrc file. The optional depth value tells swatchdog how deep into the code to put the perl code. (0=outside the main loop, 1=inside the main loop (default), 2=just inside the conditional used by the current watchfor statement, and 3=inside the throttle block).</p>

<p>Its intended use is to permit variable substitution. For example:</p>

<ul>

<p>perlcode $syslog=&quot;^\w{3}\s+\d{1,2}\s+\d{2}:\d{2}:\d{2}.*&quot;;</p>

<p>watchfor /$syslog hostname pppd/&gt;</p>

</ul>

<p>but any valid Perl is permitted. Remember the semicolon, and make judicious use of the <b>--dump-script</b> option if you run into trouble.</p>

</dd>
</dl>

<h1 id="CONFIGURATION-EXAMPLE">CONFIGURATION EXAMPLE</h1>
<pre>perlcode my $fsf_regex = '\d{2}:\d{2}:\d{2}\s+(.* file system full)';
watchfor /$fsf_regex/
    threshold track_by=$1,type=limit,count=1,seconds=60
    echo
    bell</pre>
<p>In this example, a line which contains the string &quot;file system full&quot; will be echoed and the screen bell will sound. Also, <b>threshold</b> will use what is matched within the parentheses as its key rather than trying to use the log message with its time stamp cut out. Multiple instances of the message will not be echoed if they appear within a minute of the first one. Instead the following message will be acted upon after the time interval has expired.</p>

<h1 id="SEE-ALSO">SEE ALSO</h1>

<p><b>signal(3)</b>, <b>perl(1)</b>, <b>perlre(1)</b></p>

<h1 id="NOTES">NOTES</h1>

<p>Upon receiving an ALRM or HUP signal swatchdog will re-read the configuration file and restart, except when used with the <i>--daemon</i> command line option where it will simply exit. Swatchdog will terminate gracefully when it receives a QUIT, TERM, or INT signal.</p>

<h1 id="AUTHOR">AUTHOR</h1>

<pre><code>    E. Todd Atkins
    Todd.Atkins@StanfordAlumni.ORG</code></pre>

<h1 id="AVAILABILITY">AVAILABILITY</h1>

<p>Swatchdog is a SourceForge project whose project page is at http://sourceforge.net/projects/swatchdog and homepage is at http://swatchdog.sourceforge.net</p>

<h1 id="POD-ERRORS">POD ERRORS</h1>

<p>Hey! <b>The above document had some coding errors, which are explained below:</b></p>

<dl>

<dt id="Around-line-1350">Around line 1350:</dt>
<dd>

<p>You forgot a &#39;=back&#39; before &#39;=head1&#39;</p>

</dd>
</dl>

