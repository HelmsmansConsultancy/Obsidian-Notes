Exercism: https://exercism.org/tracks/bash

Hello world in bash
> #!/usr/bin/env bash
> echo "Hello, World!"

Reverse the input string
>main () {
 >   local original="$1" reverse=""
 >   for (( i=${#original}-1; i>=0; i-- ));
 >       do reverse+="${original:i:1}"; done
 >   echo "$reverse"
>}
>main "$@"



