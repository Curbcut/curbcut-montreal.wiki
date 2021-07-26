# On this page: 
- [Git not found](#git-not-found)

## Git not found

I have Git installed but cannot use it in R studio.
Error: 

![](https://user-images.githubusercontent.com/45517534/127044559-60a0b54e-76ef-46e6-b847-4534ae5dfe34.png)

Solution: 
1. Go to Terminal tab in R studio (on the right of Console tab). Type in `which git` (press Enter). Copy the path shown. (e.g. On macOS it is usually: `/usr/local/bin/git`
2. Go to **Preferences > Git/SVN > Git executable field**, **Browse** to the path you've copied. Click Apply and you are done! 

![](https://user-images.githubusercontent.com/45517534/127044577-0bfc07c2-fb02-4853-9c1f-3e4a87376761.png)
