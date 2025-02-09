# Troubleshooting:

-Uncomment the top and bottom prints in the script to get a ton more info on how things are being processed and can easily see if its powershellpython or something else at fault.

-ensure default install for visual studio (either program files, or program files (x86) is fine)

-It may be worth restoring setuptools build.py, but doubtful in current versions of xformers or flash-attn, though other packages may be differ and future versions may as well.

-if you get a "file name length" error. I say again, FILE NAME length error, you are probably using python cmake/ninja, use windows instead.

-ensure your CUDA paths are set

-PYTHON_HOME/PATH, shouldn't really be a factor, but couldn't hurt to try either way if something goes wrong and still no fix found

-If you are using PowerShell V7 and get odd errors, try V1.0 only instead if possible.

-ensure powershell is functioning without odd behavior (I.E. profiles autoloading it into unintended environment. conda/anaconda may do this automatically sometimes)

-ensure no conflict between user and system python if present, as, if only one is setup with powershellpython, the other is working cmd, either making odd or no-change behavior likely. of course you'll want to isolate them not install on both, unless you intend to for other reasons.

-if using the portable and you already have your own environment, ensure you have switched over entirely to portable when running, I.E. 'where.exe python' and 'where.exe pip' should both have portable path at top if working correctly.

-this does not address long-path setting (addresses cmd line length) in any way and technically expects it, but also doesn't. Make sure your long-path is enabled by default.

-setting Set-ExecutionPolicy Unrestricted may be helpful whether you use ps1 scripts or not.
