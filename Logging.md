Top-level build scripts print only the progress of the build. Actual log lines of the build process are redirected to the `build.log` file in the project root. It is the first file to look if you encounter an error. Some details like environment variables and build order resolution are included in this file, too.

On some occasions, if the details inside `build.log` are not enough to understand the root cause of the failure, you will need to look inside configuration log file (`config.log`) of library compiled at that moment, which will have a path like `src/LIBRARY/config.log`.
