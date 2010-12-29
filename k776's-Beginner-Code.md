
<body bgcolor="#ffffff" text="#000000"><font face="monospace">
<font color="#a020f0">class</font>&nbsp;<font color="#2e8b57"><b>Player</b></font><br>
<br>
&nbsp;&nbsp;<font color="#2e8b57"><b>DEBUG</b></font>&nbsp;= <font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#2e8b57"><b>LONG_RANGE_ENEMIES</b></font>&nbsp;= <font color="#6a5acd">%{</font><font color="#ff00ff">&nbsp;a w </font><font color="#6a5acd">}</font>&nbsp;<font color="#0000ff"># the map chars for long range enemies</font><br>
&nbsp;&nbsp;<font color="#2e8b57"><b>MAX_HEALTH</b></font>&nbsp;= <font color="#ff00ff">20</font><br>
&nbsp;&nbsp;<font color="#2e8b57"><b>LOW_HEALTH</b></font>&nbsp;= <font color="#ff00ff">5</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">play_turn</font>(warrior)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>&nbsp;= warrior<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@health</font>&nbsp;||= warrior_health<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@walk_direction</font>&nbsp;||= <font color="#ff00ff">:forward</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@retreating</font>&nbsp;||= <font color="#ff00ff">false</font><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#0000ff"># bunch of actions</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;retreating || rest || shoot || attack || rescue_captive || turn_around || walk<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@health</font>&nbsp;= warrior_health<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#804040"><b>private</b></font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff"># Check if warrior can respond to various methods</font><br>
&nbsp;&nbsp;<font color="#0000ff"># (adds clutter, but allows this script to run 1-9 seperatly and in epic mode)</font><br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">warrior_can?</font>(method)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.respond_to?(method)<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff"># What is the warriors current health?</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Rescue the method and return max health incase health is not available</font><br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">warrior_health</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;warrior_can?(<font color="#ff00ff">:health</font>) ? <font color="#008080">@warrior</font>.health : <font color="#2e8b57"><b>MAX_HEALTH</b></font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff"># Have we lost health since last turn?</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Compare the current health with the health at the end of last turn</font><br>
&nbsp;&nbsp;<font color="#0000ff"># If current health is lower, we know we've taken some damage</font><br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">lost_health_since_last_turn?</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;lost_health = (warrior_health &lt; <font color="#008080">@health</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Player has lost health since the last turn.</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;lost_health &amp;&amp; <font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;lost_health<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">each_direction</font>(&amp;block)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[<font color="#ff00ff">:forward</font>, <font color="#ff00ff">:backward</font>, <font color="#ff00ff">:left</font>, <font color="#ff00ff">:right</font>].each <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">dir</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>yield</b></font>(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff">#</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Level methods</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Various methods for checking objects and such in our path</font><br>
&nbsp;&nbsp;<font color="#0000ff">#</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">objects_in_direction</font>(direction)<br>
&nbsp;&nbsp;&nbsp;&nbsp;warrior_can?(<font color="#ff00ff">:look</font>) \<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;? <font color="#008080">@warrior</font>.look(direction).select { |<font color="#008080">o</font>|&nbsp;!o.empty? }&nbsp;\<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;: <font color="#2e8b57"><b>Array</b></font>.new<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">first_object_in_direction_long_range_enemy?</font>(direction)<br>
&nbsp;&nbsp;&nbsp;&nbsp;objects_in_direction(direction).first &amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;objects_in_direction(direction).first.enemy? &amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#2e8b57"><b>LONG_RANGE_ENEMIES</b></font>.include?(objects_in_direction(direction).first.to_map)<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">within_distance_of_long_range_enemy?</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;each_direction <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">dir</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;first_object_in_direction_long_range_enemy?(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff"># is the first object in our walking path the stairs? (can we see it?)</font><br>
&nbsp;&nbsp;<font color="#0000ff"># not always correct (since we can only see three spaces ahead)</font><br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">can_see_stairs?</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:look</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.look(<font color="#008080">@walk_direction</font>).each <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">space</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;!space.empty? &amp;&amp; !space.captive?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Player can't see stairs, enemy in direction: </font><font color="#6a5acd">#{</font><font color="#008080">@walk_direction</font><font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;space.stairs?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Player can see stairs from current location in direction: </font><font color="#6a5acd">#{</font><font color="#008080">@walk_direction</font><font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">only_wall_in_walk_direction?</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;only_walls = objects_in_direction(<font color="#008080">@walk_direction</font>).first &amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; objects_in_direction(<font color="#008080">@walk_direction</font>).first.wall?<br>
&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Only walls in direction: </font><font color="#6a5acd">#{</font><font color="#008080">@walk_direction</font><font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;only_walls &amp;&amp; <font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;only_walls<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff"># are we ok to heal? to find out, we have to have less than perfect health,</font><br>
&nbsp;&nbsp;<font color="#0000ff"># have not been attacked since last turn, not within distance of a long</font><br>
&nbsp;&nbsp;<font color="#0000ff"># range fighter, and not heading directly into stairs (the last one helps</font><br>
&nbsp;&nbsp;<font color="#0000ff"># boost points scored in the level)</font><br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">is_ok_to_rest?</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;warrior_health &lt; <font color="#2e8b57"><b>MAX_HEALTH</b></font>&nbsp;&amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!lost_health_since_last_turn? &amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!within_distance_of_long_range_enemy? &amp;&amp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!can_see_stairs?<br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#0000ff">#</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Actions</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Return true if the player has moved (bang methods)</font><br>
&nbsp;&nbsp;<font color="#0000ff"># Return false if the player has not moved</font><br>
&nbsp;&nbsp;<font color="#0000ff">#</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">retreating</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#008080">@retreating</font>&nbsp;&amp;&amp; !lost_health_since_last_turn?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Have not been attacked so can stop retreating.</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@retreating</font>&nbsp;= <font color="#ff00ff">false</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;turn_around(<font color="#ff00ff">true</font>) <font color="#804040"><b>if</b></font>&nbsp;only_wall_in_walk_direction?<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>elsif</b></font>&nbsp;lost_health_since_last_turn? &amp;&amp; warrior_health &lt;= <font color="#2e8b57"><b>LOW_HEALTH</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Health is low and still being attacked. Turning around and retreating.</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result = turn_around(<font color="#ff00ff">true</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@retreating</font>&nbsp;= <font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;result <font color="#0000ff"># turn_around returns a boolean</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">rest</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:rest!</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;is_ok_to_rest?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Haven't been hurt since last turn, and not within reach of attacker, so healing.</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.rest!<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">shoot</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:shoot!</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;each_direction <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">dir</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;first_object_in_direction_long_range_enemy?(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Shooting enemy in direction: </font><font color="#6a5acd">#{</font>dir.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.shoot!(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">attack</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:attack!</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;each_direction <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">dir</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#008080">@warrior</font>.feel(dir).enemy?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Attacking enemy in direction: </font><font color="#6a5acd">#{</font>dir.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.attack!(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">rescue_captive</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:rescue!</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;each_direction <font color="#804040"><b>do</b></font>&nbsp;|<font color="#008080">dir</font>|<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#008080">@warrior</font>.feel(dir).captive?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Rescuing captive in direction: </font><font color="#6a5acd">#{</font>dir.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.rescue!(dir)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">turn_around</font>(quick_turn=<font color="#ff00ff">false</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font>&nbsp;<font color="#804040"><b>unless</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:feel</font>)<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#008080">@retreating</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Player already retreating so not turning around.</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;reverse_dirs = {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">:forward</font>&nbsp;=&gt; <font color="#ff00ff">:backward</font>,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">:backward</font>&nbsp;=&gt; <font color="#ff00ff">:forward</font>,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">:left</font>&nbsp;=&gt; <font color="#ff00ff">:right</font>,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">:right</font>&nbsp;=&gt; <font color="#ff00ff">:left</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;direction = reverse_dirs[<font color="#008080">@walk_direction</font>]<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;quick_turn <font color="#0000ff"># won't pivot</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Walking direction to direction: </font><font color="#6a5acd">#{</font>direction.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@walk_direction</font>&nbsp;= direction<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>elsif</b></font>&nbsp;<font color="#008080">@warrior</font>.feel(<font color="#008080">@walk_direction</font>).wall?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Pivoting direction to direction: </font><font color="#6a5acd">#{</font>direction.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@walk_direction</font>&nbsp;= direction<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.pivot!(direction) <font color="#804040"><b>if</b></font>&nbsp;warrior_can?(<font color="#ff00ff">:pivot!</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>return</b></font>&nbsp;<font color="#ff00ff">true</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#ff00ff">false</font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
&nbsp;&nbsp;<font color="#a020f0">def</font>&nbsp;<font color="#008080">walk</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>if</b></font>&nbsp;!warrior_can?(<font color="#ff00ff">:feel</font>) || <font color="#008080">@warrior</font>.feel(<font color="#008080">@walk_direction</font>).empty?<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;puts <font color="#6a5acd">&quot;</font><font color="#ff00ff">Walking to empty space in direction: </font><font color="#6a5acd">#{</font><font color="#008080">@walk_direction</font>.to_s<font color="#6a5acd">}</font><font color="#6a5acd">&quot;</font>&nbsp;<font color="#804040"><b>if</b></font>&nbsp;<font color="#2e8b57"><b>DEBUG</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#008080">@warrior</font>.walk!(<font color="#008080">@walk_direction</font>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<font color="#804040"><b>end</b></font><br>
&nbsp;&nbsp;<font color="#a020f0">end</font><br>
<br>
<font color="#a020f0">end</font><br>
<br>
</font></body>

