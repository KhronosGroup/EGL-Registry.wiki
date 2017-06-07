### How to Create a KHR Extension
1. Craft the new extension document
   * Use one of the published extensions as a template [EGL Registry](https://www.khronos.org/registry/EGL/)
   * Include the standard fields:
   * _Name_ ( Name of the extension: EGL_XXX_something_descriptive, XXX is company acronym, "KHR" for Khronos, or "EXT" for multiple vendors )
   * _Name strings_ ( Strings returned by calling eglQueryString for EGL_EXTENSIONS )
   * _Contributors_ ( Authors and contributors of this extension )
   * _Contact_ ( Author or primary contact of company )
   * _Status_ ( Draft | Complete )
   * _Version_ ( For drafts use 0.1 .. 0.9, for completed start with 1.0 )
   * _Number_ ( extension number - assigned when requesting merge to [github EGL Registry](https://github.com/KhronosGroup/EGL-Registry ) )
   * _Extension type_ ( Display | Client | Device ) Display is display dependent, i.e. window system. Client is display independent. Device is for device/GPU specific.
   * _Dependencies_ ( list of extension that are needed for this extension, and EGL Spec version )
   * _Overview_  ( Describe the purpose of the extension )
   * _New types_ , _New functions_ and _New Tokens_
   * Specification modifications - changes to the specification to edit in this extension.
   * _Errors_
   * _Issues_ ( Describe issues or design decisions )
   * _Revision History_
2. Create branch
   * Go to [KhronosGroup/EGL-Registry code](https://github.com/KhronosGroup/EGL-Registry)
   * Click "Fork" to make a clone to your own repository space.
   * Create a working branch for your extension spec in your repo; however, on the merge-back step, merge back to the EGL-Registry/master repo
   * Click button "Branch:Master" and then create a new branch name
   * Give the branch a descriptive "Branch name" that is indicative of the extension - such as the extension Name.
   * Create from "master" branch
   * click Create branch
3. Make the modifications ad described in the README.md
   * go to "Extensions" folder and click "Upload Files"; you can edit or upload
   * Add commit message for change and commit
4. Create a **Pull Request** to merge your branch back to master
   * Click "Pull Request"
   * Select source branch - your created branch; and Target branch - KhronosGroup/EGL-Registry master
   * Fill in the "Description". If this extension is the result of a issue, please add the issue number to the PR description
   * Add reviewer "oddhack Jon Leech"
   * Click "Create pull request" - it now goes to Jon for review
5. Address all Conversation opened on the PR and resolve them - make changes as needed
6. When the extension is ready
   * Add Comment ready to merge for Jon

