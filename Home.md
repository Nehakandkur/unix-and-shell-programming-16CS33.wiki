Welcome to the unix-and-shell-programming-16CS33 wiki!
NAME
       lessecho - expand metacharacters

SYNOPSIS
       lessecho [-ox] [-cx] [-pn] [-dn] [-mx] [-nn] [-ex] [-a] file ...

DESCRIPTION
       lessecho  is  a  program that simply echos its arguments on standard output.  But any metacharacter in the output is preceded by an
       "escape" character, which by default is a backslash.

OPTIONS
       A summary of options is included below.

      

       -cx    Specifies "x" to be the close quote character.

       -pn    Specifies "n" to be the open quote character, as an integer.

       -dn    Specifies "n" to be the close quote character, as an integer.

       -mx    Specifies "x" to be a metachar.  By default, no characters are considered metachars.

       -nn    Specifies "n" to be a metachar, as an integer.

       
![screenshot from 2018-09-18 16-01-03](https://user-images.githubusercontent.com/43085310/45682058-daf9f600-bb5c-11e8-8dc0-a29af938f194.png)












