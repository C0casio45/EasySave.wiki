# Progression file usage

## Sample code

```json
[
    {
        "SName": "MyBeautifulImage",
        "DTimeStamp": "22/11/2021 16:02:03",
        "SState": "Active",
        "LTotalFilesToCopy": 3,
        "LTotalFilesSize": 13105,
        "LNumberFilesLeftToDo": 2,
        "LSizeFilesLeftToDO": 13090,
        "SSourceFilePath": "D:\\IMG music\\images\\toto.txt",
        "STargetFilePath": "D:\\IMG music\\test\\toto.txt"
    },
    {
        "SName": "MySuperbText",
        "DTimeStamp": "",
        "SState": "END",
        "LTotalFilesToCopy": 0,
        "LTotalFilesSize": 0,
        "LNumberFilesLeftToDo": 0,
        "LSizeFilesLeftToDO": 0,
        "SSourceFilePath": "",
        "STargetFilePath": ""
    },
    {
        "SName": "MyNiceFolder",
        "DTimeStamp": "",
        "SState": "END",
        "LTotalFilesToCopy": 0,
        "LTotalFilesSize": 0,
        "LNumberFilesLeftToDo": 0,
        "LSizeFilesLeftToDO": 0,
        "SSourceFilePath": "",
        "STargetFilePath": ""
    },
    {
        "SName": "MyIrresitibleMusic",
        "DTimeStamp": "",
        "SState": "END",
        "LTotalFilesToCopy": 0,
        "LTotalFilesSize": 0,
        "LNumberFilesLeftToDo": 0,
        "LSizeFilesLeftToDO": 0,
        "SSourceFilePath": "",
        "STargetFilePath": ""
    },
    {
        "SName": "MyIncredibleProject",
        "DTimeStamp": "",
        "SState": "END",
        "LTotalFilesToCopy": 0,
        "LTotalFilesSize": 0,
        "LNumberFilesLeftToDo": 0,
        "LSizeFilesLeftToDO": 0,
        "SSourceFilePath": "",
        "STargetFilePath": ""
    }
]
```

_Notice that you can have up to 5 saves_

## Explanation

Each time a file is moved, this file is uploaded and, by this way see the preogression of the save, and wich save is currently working

`SName` is the name of the save
`DTimeStamp` is the date and time of the last moved object (file)
`SState` is the state of the save (active if currently working and end if finished)
`LTotalFilesToCopy` is the number of files that we need to copy
`LNumberFilesLeftToDo` is the number of files remaining
`LSizeFilesLeftToDO` is the size (in bytes) remaining
`SSourceFilePath` is the path of the files / folder to copy
`STargetFilePath` is the path of the save