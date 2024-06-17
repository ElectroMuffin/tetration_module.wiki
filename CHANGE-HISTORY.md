# Ver 1
`# Made by ElectroMuffin (posted on GitHub)`

`def tetrate(num, tet_by):`\
`    if tet_by == 1:`\
`        return num`\
`    else:`\
`        return num ** tetrate(num, tet_by - 1)`

`def tetrate_iteration(num, tet_by):`\
`    while tet_by > 0:`\
`        num = num ** num`\
`        tet_by = tet_by - 1`\
`    return num`

This is the original code, but the iteration method had major flaws
1. When it does, for example, 2^2, the next thing it does is 4^4, istead of 4^2
2. The while loop is set to `tet_by > 0`, when it should be `tet_by > 1`
The recursive method works ok

# Ver 2
`# Made by ElectroMuffin (posted on GitHub)`

`def tetrate(num, tet_by):`\
`    if tet_by == 1:`\
`        return num`\
`    else:`\
`        return num ** tetrate(num, tet_by - 1)`

`def tetrate_iteration(num, tet_by):`\
`    result = num`\
`    while tet_by > 1:`\
`        result = result ** num`\
`        tet_by -= 1`\
`    return result`

This is the code, updated to fix the issues mentioned above with tetrate iteration and make it cleaner


**Current version:** Ver 2