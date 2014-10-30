

As a page request is made, the flow of decisions made by the `FileOrganiser` is as follows:

1) Does the `static-fingerprint` file exist?

	* *Yes*? Go to step 2.
	* *No*? Go to step 5.

2) Is the application in production mode?

	* *Yes*? Go to step 8.
	* *No*? Go to step 3.

3) Fingerprint the static source files.

4) Does the new fingerprint match the `static-fingerprint` file?

	* *Yes*? Go to step 8.
	* *No*? Go to step 5.

5) Purge all static files within the www directory.

6) Copy all static files from the src directory to the www directory.

7) Write a new `static-fingerprint` file.

8) Create a fingerprint of the DOM head's static file requirements.

9) Do the Style and Script directories exist within the www directory, with the current fingerprint?

	* *Yes*? Done!
	* *No*? Go to step 10.

10) Copy and compile the required files into the fingerprinted www directories.