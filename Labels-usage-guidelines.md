## We recommend to use labels only in this cases


![bug](https://user-images.githubusercontent.com/105667799/174024471-4f3dc44f-85d3-4ef0-b9a8-268ad77ca800.png)

Something isn't working.
Indicates an unexpected problem or unintended behavior.

#

![engine](https://user-images.githubusercontent.com/105667799/170533338-082f808e-b74b-437d-802e-568099036b1e.png)

This label applies to the issues and pull requests related to `org.utbot.engine` package.
Use it if your issue or fix deals with model construction (including Soot and Jimple),
memory modeling, symbolic values, wrappers, mocking, value resolving, or interaction
with the SMT solver.

Path selector issues generally should also have the "engine" label, unless the problem
is specific to a ML-based path selection algorithm.

#

![ui](https://user-images.githubusercontent.com/29856383/171006007-3ad32d41-1968-4a43-ac4b-f68f016f978b.png)


This label applies to the issues and pull requests related to `org.utbot.intellij` module.
Use it if your changes in code are related to plugin UI appearance (mostly `ui` package)
or close functionality: frameworks installation, sarif reports generation, etc.

#

![codegen](https://user-images.githubusercontent.com/29856383/171006369-d7810250-258d-4b8d-8321-2742bd0a81db.png)


This label applies to the issues and pull requests related to `org.utbot.framework.codegen`package.
Use it if your issue or fix deals with generating (rendering) code of unit tests based on obtained
from symbolic engine executions. It may relate to generation on both supported languages (Java and Kotlin). 
Code generator related class names are often marked with `Cg` prefix or with `CodeGenerator` suffix.

#

![documentation](https://user-images.githubusercontent.com/105667799/170533255-7fe1342b-4121-44f8-8678-78e52581235e.png)

Indicates a need for improvements or additions to documentation.


#

![duplicate](https://user-images.githubusercontent.com/105667799/170533304-e0f95623-1fa5-427b-8545-ceb4113de597.png)

This issue or pull request already exists.
Indicates similar issues, pull requests, or discussions.

#

![enhancement](https://user-images.githubusercontent.com/105667799/170537552-fba154f5-14b8-4054-aa3b-d0c7a040677f.png)

New feature or request.

#

![good first issue](https://user-images.githubusercontent.com/105667799/170537570-ae56bc9f-19b7-4864-8a92-05e5b7f5f342.png)

Good for newcomers.
Indicates a good issue for first-time contributors.

#

![help wanted](https://user-images.githubusercontent.com/105667799/170537578-37181739-204f-4527-a337-17333d45542d.png)

Extra attention is needed.
Indicates that a maintainer wants help on an issue or pull request.

#

![invalid](https://user-images.githubusercontent.com/105667799/170537586-ef98f24c-d12d-47b3-95eb-e396c2a14337.png)

This doesn't seem right.
Indicates that an issue, pull request, or discussion is no longer relevant.

#

![question](https://user-images.githubusercontent.com/105667799/170537612-daeed618-7cc2-44e6-9d67-d74939761dae.png)

Further information is requested. 
Indicates that an issue, pull request, or discussion needs more information.

#

![wontfix](https://user-images.githubusercontent.com/105667799/170537619-538ec3a4-1f50-4f19-8bf3-71ce7e2d1afe.png)

This will not be worked on. 
Indicates that work won't continue on an issue, pull request, or discussion.