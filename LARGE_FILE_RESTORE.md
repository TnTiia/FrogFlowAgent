# Large File Restore

`2026073094-作品主文件夹/01作品文件夹：2026073094-01作品与答辩材料/安装包.zip` is stored as split Git LFS parts because GitHub rejected the original 4GB file for this repository's LFS limit.

Parts:

- `2026073094-作品主文件夹/01作品文件夹：2026073094-01作品与答辩材料/安装包.zip.part001`
- `2026073094-作品主文件夹/01作品文件夹：2026073094-01作品与答辩材料/安装包.zip.part002`
- `2026073094-作品主文件夹/01作品文件夹：2026073094-01作品与答辩材料/安装包.zip.part003`

To restore it on Windows PowerShell from the repository root:

```powershell
$dir = "2026073094-作品主文件夹\01作品文件夹：2026073094-01作品与答辩材料"
$target = Join-Path $dir "安装包.zip"
$parts = @(
    (Join-Path $dir "安装包.zip.part001"),
    (Join-Path $dir "安装包.zip.part002"),
    (Join-Path $dir "安装包.zip.part003")
)

$output = [System.IO.File]::Create($target)
try {
    foreach ($part in $parts) {
        $input = [System.IO.File]::OpenRead($part)
        try {
            $input.CopyTo($output)
        }
        finally {
            $input.Close()
        }
    }
}
finally {
    $output.Close()
}
```
