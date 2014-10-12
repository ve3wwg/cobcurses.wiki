=NC-ADDCH=
This API causes a single character to be written to the terminal screen at the current cursor position, using the current colour pair (when using colour) and the current terminal attribute. The cursor position moves right to the next character position on the terminal.
==Copy Book==
[[COBCURSQ_Explained| COBCURSQ]]
===Call===
<pre>
    PERFORM NC-ADDCH
</pre>
===Inputs===
<pre>
    01  NC-COBCURSES.
        20  NC-CHAR                 PIC X(1).
</pre>
===Outputs===
None.
{|
! RETURN-CODE 
! Notes 
|-
| NC-RET-OK 
| Succesful 
|}
===Notes===
# Normally the application developer should use NC-ADDSTR for lower overhead cost, when writing more than one character.
# Depending upon the terminal characteristics and the ncurses(3X) terminal definition, the cursor may wrap around to the next line if you write to the last column on a line. Further problems may occur when writing the last character of the last line on some terminals.

----
Return to the [[COBCURSQ_Explained|COBCURSQ API Index]].