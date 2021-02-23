## Steps to find the code from the CPU Profiler and a .js.map file

1. Get the `.cpuprofile` file from the user. They can get that file by following this [instructions](https://github.com/Microsoft/vscode/wiki/Performance-Issues#profile-the-running-extensions).
2. Get the extension version the user used, either from the [VS Code marketplace](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter), [Azure](https://ms.portal.azure.com/#blade/Microsoft_Azure_Storage/ContainerMenuBlade/overview/storageAccountId/%2Fsubscriptions%2Fdaa135f2-0a85-4d87-bda5-7e765966cd64%2Fresourcegroups%2FPVSC%2Fproviders%2FMicrosoft.Storage%2FstorageAccounts%2Fpvsc/path/extension-builds-jupyter/etag/%220x8D553B28031868D%22/defaultEncryptionScope/%24account-encryption-key/denyEncryptionScopeOverride//defaultId//publicAccessVal/Blob), or build it yourself.
3. Open the `.cpuprofile` file in the Edge devtools or directly on VS Code to find an identifiable function that we can find on a minimized js file.

These profilers help find the slow functions, which file they're in, and which line. In this case, the slow function is `l` and gets called by `t.getDependencies`, both on `extension.js` and on line 47.

![DevToolsProfiler](https://user-images.githubusercontent.com/20347396/108918007-825c9c00-75e5-11eb-8386-0ac06fcabf1c.png)

![VSCodeProfiler](https://user-images.githubusercontent.com/20347396/108917990-78d33400-75e5-11eb-9704-296c35891b91.png)

Also, open it on notepad since neither Edge nor VS Code display the column the function is at. In this case, the `l` function is on column `256673`.

![NotepadProfiler](https://user-images.githubusercontent.com/20347396/108917196-38bf8180-75e4-11eb-97dd-f90922a254e6.png)

4. Use this [tool](https://www.npmjs.com/package/source-map-cli) to find the file and function that causes the performance issue. Open a terminal in the folder where the .js and the .js.map file are located, and run `source-map resolve <path>.js.map <line> <column>`. In this case, the file in the project with the slow function is `planner.js`, and the function is `dependencies.forEach(...)`.

![source-map-cli](https://user-images.githubusercontent.com/20347396/108917234-496ff780-75e4-11eb-94ba-9e4053d92960.png)