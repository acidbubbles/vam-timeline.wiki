When a new version of Timeline is released, here's how to update it.

I suggest you create a backup of your scene. While I do my best to avoid breaking changes, I _can_ screw up!

1. If your scene is currently opened, save your scene, and re-open it (otherwise you'll lose all changes since the last time you _opened_ it)
2. Under every atom containing Timeline, use Select file and select the new version
3. Once every atom has been updated, check that everything still works. You can save your scene, it's now referencing the latest version!

## Alternative method 1:

You can exit vam, delete the old version's var file. When you re-open your scene, VaM will automatically point to the latest Timeline version available.

## Alternative method 2:

Alternatively, you can "find an replace" in the scene's json.