# antigravity login fix

How to fix the antigravity login issue!

## How to fix on all platforms

1. Navigate to the app directory.
2. Go to `resources/app/out` (or `resources\app\out` on Windows).
3. Add `BigInt.prototype.toJSON = function() { return this.toString(); };` to the beginning of `main.js`.
4. Launch Antigravity. The login should work now!

## Detailed instructions on Linux

### Download Antigravity

Go to https://antigravity.google/download/linux and download the source tarball.

Extract it to a directory you won't forget.

### Apply the login fix

Go to the extracted `Antigravity` folder and navigate to `resources/app/out`. Open `main.js` (I used nano, because it is a huge file, which put it in read-only mode in KWrite) and add `BigInt.prototype.toJSON = function() { return this.toString(); }; ` to the top of the folder. Save, exit, and go back to the root of the `Antigravity` folder. Launch the `antigravity` executable. Now you should be able to log in with google!

## Credits

I found the fix on [this Reddit thread](https://www.reddit.com/r/google_antigravity/comments/1rvddee/fix_antigravity_hangingstuck_on_sign_in_with/).