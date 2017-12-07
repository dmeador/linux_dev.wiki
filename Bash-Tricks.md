
Separate file and path in bash:

```bash
$ foo=/usr/local/bin/bar
$ echo "${foo##*/}"
bar
$ echo "${foo%/*}"
/usr/local/bin
```

Variable substring in bash:

```bash
$ foo=abcdefg
$ echo ${variable:0:3}
abc
$ echo ${variable:1}
bcdefg
```

Case examples:
```bash
#!/bin/bash
NOW=$(date +"%a")
case $NOW in
	Mon)	
		echo "Full backup";;
	Tue|Wed|Thu|Fri)
		echo "Partial backup";;
	Sat|Sun)	
		echo "No backup";;
	*) ;;
esac
```
```bash

```

Process Substitution:
```bash
while read -r line \
do
    echo "$line"
done < <$(find . -type f)
```
```bash
$(find . -type f) | \
while read -r line
do
    echo "$line"
done 
```

