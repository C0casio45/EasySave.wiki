# Logs file usage

## Sample code

```json
[
  {
    "StartTime": "22/11/2021 15:42:34",
    "EndTime": "22/11/2021 15:42:34",
    "SourceFilePath": "C:\\IMG\\images\\sampleImage.PNG",
    "TargetFilePath": "D:\\Save\\images\\sampleImage.PNG",
    "SName": "MyBestPicture",
    "FileSize": 10964
  },
  {
    "StartTime": "22/11/2021 16:00:55",
    "EndTime": "22/11/2021 16:00:55",
    "SourceFilePath": "D:\\text\\MyBeautifulText.txt",
    "TargetFilePath": "D:\\save\\text\\MyBeautifulText.txt",
    "SName": "MyBeautifulText",
    "FileSize": 16
  }
]
```

## Explanation

`StartTime` is the start of the save
`EndTime` is the end of the process of save
`SourceFilePath` is the path to the folder / file to save
`TargetFilePath` is the path were the file / folder is saved
`SName` is the name of the save
`FileSize` is the size (in bytes)

## Notice

Logs are grouped by day in differents files