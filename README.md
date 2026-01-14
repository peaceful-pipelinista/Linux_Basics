# Linux Basics

This repository has basic Linux commands related to file handling, file viewing, searching patterns, compression, permissions, downloading files, and environment variables.

## Task 1: Creating and Renaming Files/Directories

```bash
mkdir test_dir
cd test_dir
touch example.txt
mv example.txt renamed_example.txt
```

### Explanation
* Created a directory using mkdir
* Moved inside the directory using cd
* Created an empty file using touch
* Renamed the file using mv

## Task 2: Viewing File Contents

```bash
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```

### Explanation
* Displayed the full contents of the file using cat
* Viewed the first few lines using head
* Viewed the last few lines using tail

## Task 3: Searching for Patterns

```bash
grep root /etc/passwd
```

### Explanation
* Used grep to find all lines containing the word root in /etc/passwd

## Task 4: Zipping and Unzipping

```bash
zip -r test_dir.zip test_dir
mkdir unzipped_dir
unzip test_dir.zip -d unzipped_dir
```

### Explanation
* Compressed the directory using zip
* Created a new directory for extraction
* Extracted the zip file using unzip

## Task 5: Downloading Files

```bash
wget https://example.com/sample.txt
```

### Explanation
* Downloaded a file from the internet using wget
* The file was saved in the current directory

## Task 6: Changing Permissions

```bash
touch secure.txt
chmod 444 secure.txt
```

### Explanation
* Created a file using touch
* Changed file permissions to read-only for everyone using chmod

## Task 7: Working with Environment Variables

```bash
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```

### Explanation
* Set a new environment variable using export
* Verified the variable value using echo