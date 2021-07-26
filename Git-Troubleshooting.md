# On this page: 
- [Git not found](#git-not-found)

## Git not found

I have Git installed but cannot use it in R studio.
Error: 

![](https://user-images.githubusercontent.com/45517534/127044559-60a0b54e-76ef-46e6-b847-4534ae5dfe34.png)

Solution: 
1. Go to Terminal tab in R studio (on the right of Console tab). Type in `which git` (press Enter). Copy the path shown.  
(e.g. On macOS it is usually: `/usr/local/bin/git`)

![](https://user-images.githubusercontent.com/45517534/127051000-2262d9ce-4314-4fef-8b24-f7aae1d8ba7b.png)

2. Go to **Preferences > Git/SVN > Git executable field**, **Browse** to the path you've copied. Click Apply and you are done! 

![](https://user-images.githubusercontent.com/45517534/127050445-364b4a35-f6e4-44f2-bed3-c0ef11eaf66e.png)
