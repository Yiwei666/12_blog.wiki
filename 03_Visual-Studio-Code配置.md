
VS Code 中各种编程语言的配置

# 1. Python

### 1. 解决输出中无法正确解析中文字符的问题

在Visual Studio Code中，你可以按以下步骤打开`settings.json`文件并添加`code-runner.executorMap`的相关设置：

1. 打开 VS Code。
2. 点击左侧的“设置”图标（齿轮状图标），或者按下 `Ctrl + ,` 快捷键，以打开用户设置。
3. 在右上角找到`“打开设置（JSON）”`图标（从右往左第三个图标），点击进入 JSON 格式的设置文件。

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240103-155610.png" alt="Image Description" width="800">
</p>

默认内容如下：

```json
{
    "security.workspace.trust.untrustedFiles": "open",
    "C_Cpp.default.includePath": [
    
    ],
    "[python]": {
        "editor.formatOnType": true
    },
    "editor.inlineSuggest.enabled": true,
    "workbench.editor.empty.hint": "hidden",
    "files.autoGuessEncoding": true
```


4. 在上述`settings.json`中输入`code-runner.executorMap`，会自动补全该设置对应的内容，将python对应部分设置为如下即可

```json
"python": "set PYTHONIOENCODING=utf8 && python"
```

修改后的完整设置如下：

```json
{
    "security.workspace.trust.untrustedFiles": "open",
    "C_Cpp.default.includePath": [
    
    ],
    "[python]": {
        "editor.formatOnType": true
    },
    "editor.inlineSuggest.enabled": true,
    "workbench.editor.empty.hint": "hidden",
    "files.autoGuessEncoding": true,
    "code-runner.executorMap": {
        "javascript": "node",
        "java": "cd $dir && javac $fileName && java $fileNameWithoutExt",
        "c": "cd $dir && gcc $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "zig": "zig run",
        "cpp": "cd $dir && g++ $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "objective-c": "cd $dir && gcc -framework Cocoa $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "php": "php",
        "python": "set PYTHONIOENCODING=utf8 && python",
        "perl": "perl",
        "perl6": "perl6",
        "ruby": "ruby",
        "go": "go run",
        "lua": "lua",
        "groovy": "groovy",
        "powershell": "powershell -ExecutionPolicy ByPass -File",
        "bat": "cmd /c",
        "shellscript": "bash",
        "fsharp": "fsi",
        "csharp": "scriptcs",
        "vbscript": "cscript //Nologo",
        "typescript": "ts-node",
        "coffeescript": "coffee",
        "scala": "scala",
        "swift": "swift",
        "julia": "julia",
        "crystal": "crystal",
        "ocaml": "ocaml",
        "r": "Rscript",
        "applescript": "osascript",
        "clojure": "lein exec",
        "haxe": "haxe --cwd $dirWithoutTrailingSlash --run $fileNameWithoutExt",
        "rust": "cd $dir && rustc $fileName && $dir$fileNameWithoutExt",
        "racket": "racket",
        "scheme": "csi -script",
        "ahk": "autohotkey",
        "autoit": "autoit3",
        "dart": "dart",
        "pascal": "cd $dir && fpc $fileName && $dir$fileNameWithoutExt",
        "d": "cd $dir && dmd $fileName && $dir$fileNameWithoutExt",
        "haskell": "runghc",
        "nim": "nim compile --verbosity:0 --hints:off --run",
        "lisp": "sbcl --script",
        "kit": "kitc --run",
        "v": "v run",
        "sass": "sass --style expanded",
        "scss": "scss --style expanded",
        "less": "cd $dir && lessc $fileName $fileNameWithoutExt.css",
        "FortranFreeForm": "cd $dir && gfortran $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "fortran-modern": "cd $dir && gfortran $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "fortran_fixed-form": "cd $dir && gfortran $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "fortran": "cd $dir && gfortran $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "sml": "cd $dir && sml $fileName",
        "mojo": "mojo run"
    },
    "editor.codeActionsOnSave": {}
}
```

注意：code-runner.executorMap 是一个用于配置不同编程语言执行器的设置。这个设置允许你为每种支持的编程语言指定一个执行器，以便在运行代码时使用特定的执行环境。

# 2. PHP




# 3. C/C++




# 4. Go





# 5. Java















