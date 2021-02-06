# Decoder++

```
Name: Decoder++
Group:
Command: dpp --dialog -f %F
[ ] Run in background
[ ] Run in terminal
[X] Output should replace selection
[ ] Show preview
```

# Diff
```
Name: add Request/Response
Group: stack
Command: echo %R >> $HOME/burp-send-to.stack
[X] Run in background
[ ] Run in terminal
[ ] Output should replace selection
[ ] Show preview
```

```
Name: clear
Group: stack
Command: echo -n '' > $HOME/burp-send-to.stack
[X] Run in background
[ ] Run in terminal
[ ] Output should replace selection
[ ] Show preview
```

```
Name: diff
Group: stack
Command: meld $(paste -sd' ' $HOME/burp-send-to.stack)
[X] Run in background
[ ] Run in terminal
[ ] Output should replace selection
[ ] Show preview
```

# Headers

Some tools require a specific header format which is not directly supported by the ```Burp Send-To``` extension. However, with a wrapper-script we can work around it:

```
Name: headers
Group: misc
Command: header_script.sh %U %E
[ ] Run in background
[X] Run in terminal
[ ] Output should replace selection
[X] Show preview
```

***header_script_1.sh***
```
#!/bin/bash
url="${1}"
headers="$(sed ':a;N;$!ba;s/\n/\\n/g' ${2})" # Replace newlines in header-file with a literal "\n"
/path/to/tool -u "${url}" --headers "${headers}"
```

***header_script_2.sh***
```
#!/bin/bash
url="${1}"
headers_file="${2}"
header_options=""
while read header || [ -n "${header}" ]; do
        header_options+=" -H '${header}'"
done< <(tail -n+2 "${headers_file}")
/path/to/tool -u "${url}" ${header_options}
```

Here's another short script to extract header values from a file:
```
#!/bin/bash
# ##################################################
# NAME:
#   extract-header-value.sh
# DESCRIPTION:
#   extracts a header value by key from a given file
# ##################################################

function extract_header_value_by_key() {
        _header_file="${1}"
        _key="${2}"
        while read line; do
                key="$(echo "${line}" | cut -f1 -d':')"
                value="$(echo "${line}" | cut -f2- -d' ')"
                if [ "${key}" = "${_key}" ]; then
                        # Prints value on matching key ...
                        echo "${value}"
                        break
                fi
        done< "${_header_file}"
}

function usage() {
        echo "usage: $(basename $0) <filename> <key>"                           >&2
        exit 1
}

if [ $# -ne 2 ] ; then
        usage
        exit 1
fi

header_file="${1}"
key="${2}"
extract_header_value_by_key "${header_file}" "${key}"
```