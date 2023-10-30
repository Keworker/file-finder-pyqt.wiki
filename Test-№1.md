# Test 1

Test №1 gives us answer for this question:

> Is multithreding useful for searching files or it's depends only on speed of SSD/HDD ?

We created test for it. It outputs average time between pushing results and whole time of searching. For the same directory (we use our user home directory for test) the difference in speed was about 3-4 times. 

This test caused "[Search for files with QThread #23](https://github.com/Keworker/file-finder-pyqt/issues/23)" issue. 

### What are tests?

In our project we have `test-site` directory that contains some tests that shows why some solutions were chosen in our project. For each test in `test-site` we create wiki-page and `ABOUT.md`. Some tests are not related to existing solutions, but caused issues to do it. 
