# Update from earlier versions

To update from an earlier version or to switch away from the official uploader, please do the following steps:

 * Update to **Unity 2020.3.18f1** (if you haven't done so)

   *After the update, it is likely you get some error messages in the console window because of an old uploader installed. We'll deal with them.*

 * Check "Assets" and delete the old uploader, if present:
   * "Altspace_Unity_Uploader" for any version of this uploader prior to 2.0.0
   * "Altspace" (and a number of other directories) for any version of the official uploader prior to 0.9.0
 * (Optional) Open the package manager (see [Installation](https://github.com/willneedit/AltspaceUnityUploader/wiki/Installation) how this is done) select the official Altspace Uploader package and hit "remove"

   *Maybe you need to do an additional step in Microsoft's Mixed Reality Tools, if you installed the uploader that way*

 * (Optional, paranoid) Uninstall the "Oculus XR plugin" and "XR Management plugin" as well, to avoid any version conflicts when this uploader gets installed.

 * Done - you cleaned out your project and are ready to install the uploader as described in [Installation](https://github.com/willneedit/AltspaceUnityUploader/wiki/Installation).
 