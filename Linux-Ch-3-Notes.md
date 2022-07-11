Welcome to the Linux_Notes wiki!

# Chapter 3: Text Utilities

## The cat command (concatenate)
* the cat command merges two or more files into a single file:

`$cat file1 file2 > file3`

* can also be used to display the contents of a file to the terminal:

`$cat file1`

## The more & less commands
* while the `cat` command can be used to display the contents of a file to the terminal, it doesn't "pause" the display
* use the `more` command to view a file one page at a time
* the `less` command uses many of the navigation keys used by the **vi** text editor in addition to ones used with `more`

## The file command
* only text files should be displayed, not binary files
* displaying binary file can cause terminal corruption
* either logout or run the reset command to fix terminal corruption
* to view file contents type, use the file command

`$file _file name_`

## The split command
* the split command will break large files into smaller files
* useful for file transfer when large files create problems
* syntax
` split [OPTION]...[INPUT [PREFIX]]`
* INPUT is a file stdin
* By default the new files will be named with a prefix of x and a suffix of aa, ab, etc
* Example: the first file would be called xaa, the second file would be called xab, etc
* the `-d` option splits files to have a numeric suffix instead of a default alphabetic suffix
* the file names will start with the PREFIX, if specified; if not, specified, then "x" is used

## The nl command
* the `nl` command will number the lines of its output
* by default will only number lines that are not blank
* to number every line use:
`$nl -ba`

## The head command
* The `head` command views the beginning of a file or output of another command
* displays 10 lines by default
* use `-n` to specify a different number of lines to display:
`$head -n -30`

## The tail command
* the `tail` command views the end of a file or output of another command
* displays 10 lines by default
* use `-n` to specify a different number of lines to display 
` $tail-n -25 `
* use ` -f ` to "follow" file changes

## The paste & join command
* the ` paste ` command merges the lines of one or more files, line by line, using a tab delimiter by default
* use ` -d ` to specify a different delimiter
* the ` join ` command merges files, matching the values of fields to determine which lines to combine
* use ` -t ` to specify a different delimiter

## The expand & unexpand commands
* the ` expand ` command will convert tab characters into spaces
* the ` unexpand ` command will convert space characters into tabs
* use full to make the content of files consistent
* use ` -t ` to specify a tab stop position

## The cut command
* the ` cut ` command extracts fields of information from a text file

` $head -1 /ect/passwd | cut -d: -f1,5,6,7 root:root:/root:/bin/bash `

* default field separator is space or tab
use -d to change field separator

## The sort command
* the ` sort ` command displays a file sorted on a specific field of data
* to specify the fields to sort from first to last, you can use one of more -k options
* use the "n" value to perform numeric sorts
` $sort -t ',' -k1n os.csv
1970,Unix,Richie
1970,Unix,Thompson
1987,Minix,Tanenbaum
191,Linux,Torvalds `

* use the 'r' value to reverse sort order
* use the -u option to remove duplicate lines

## The uniq command
* the uniq command removes duplicate lines from sorted documents
* use ` -c ` to get a count of each line

## The fmt command
* the ` fmt ` command does very simple text formatting
* the most common purpose is to format a text file with a maximum line width
* use ` -w ` option to specify the width of each line

## The pr command
* the ` pr ` command prepares a file for printing by 
> * breaking the file into "pages"
> * displaying header info at the top of each page
* use ` -l ` to specify lines per page
* use ` -d ` to double space
* use ` -o ` to specify a margin

## The od command
* the ` od ` command performs an octal dump of data by default
* used to display the contents of a file when it contains non-printable characters

<img width="600" alt="Screen Shot 2022-07-09 at 5 47 29 PM" src="https://user-images.githubusercontent.com/85648061/178127196-6c86bd10-1f8d-4c49-83b3-0116297e48b3.png">

## The sed command
* the stream editor command ` sed ` can be used to modify text
` sed 's/Apple/Animal/' alpha-first.text `
* use `-i` to modify the original file
* replace first occurrence only by default
* use ` -g ` to modify all occurrences
* use ` -i ` to perform case insensitive matches
* use `i\` to insert
* use ` a\ ` to append
* use ` d` to delete changes
* use `c\` to change lines
* use ` -e` to provide multiple changes




