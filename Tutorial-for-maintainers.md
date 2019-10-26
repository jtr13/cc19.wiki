**TODO**
1. Write the thorough details in 2.1. Done
2. Step 2.2 is meaningless if `yml` is not changed.  Done
3. Put library into `DESCRIPTION` and `.travis.yml`.  Done

For info about 2 and 3, please refer to the [latest closed request](https://github.com/jtr13/cc19/pull/20). 

---

This tutorial describes the entire workflow of pull request management. Students create pull requests from their branches. Our job is to merge them to the master branch if all requirements are met or request changes otherwise. Refer to the submission instructions on the class website for more information regarding the Bookdown structure.

There are two main steps before any pull request can be merged into the master branch.

## 1. Tagging and assigning

**CC1 and CC2 are responsible for this part.**

When each pull request comes in, it will be tagged with two labels: type label and content label, which is the same as the [Google Sheet on Courseworks](https://courseworks2.columbia.edu/courses/86100/modules/items/755139). A maintainer will be assigned (referred to as `assignee` in step 2), and he/she will be responsible for checking whether all requirements are met.  



## 2. Requirement checking and request handling 

**CC8, CC9, and CC10 are responsible for this part.** 

There are certain checks that a pull request needs to pass before it can be merged into the master branch. When you are assigned a pull request, work on that pull request by following the steps below.

### 2.1 Submission requirements

#### 2.1.0 Branch name
A pull request must not be from a master branch of contributors' fork. If it is, let contributors know that they need to create a new branch. You can direct them to this [link](https://edav.info/github.html#fixing-mistakes) which explains what to do if you forgot to branch.

#### 2.1.1 `.Rmd` File Format
1. The `.Rmd` filenames in the project repo are words only and joined with underscores, i.e. Do not include whitespace in the name.
2. The `.Rmd` files must not contain the YAML header (the section at the top of the `.Rmd` that includes name, title, date, output, etc.) including the --- line.
3. The first line starts with a single hashtag (#) followed by a project name (this does not have to be exact same as the project folder name and may include white space). No single # headers are used anywhere else in the document (multiple hashtag headers (e.g. ##, ###) are fine).
4. The second line must be a blank line.

#### 2.1.2 Files in Directory
1. There must not be any `.html` files in the root and any subdirectories.
2. Additional resources are in `resources/<project_name>/` only.

### 2.2 Response

You will either merge a pull request or request a change.

#### 2.2.1 Request a change

If there is any requirement that a request does not meet, request a change and add reasons why the pull request cannot be merged. 

<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/Check-1-format.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/request_change-2-lines.png" width="480">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/request_change-2-files.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/request_change-3-submit%20review.png" width="480">
</p>

Then, add a `bug` label to this pull request. 

Your job for this pull request is done for now. Once contributors fix their requests, repeat the checking in 2.1 again on updated requests.

#### 2.2.2 Ready to Merge(?)

If everything looks good (yay), the uploader's work finishes. For maintainers, **before merging, there're two more things needs to be done.**

### 2.3 Add Packages and the Rmd into Yml

Following steps will make the bookdown built successfully. 
1. In `_bookdown.yml`, add the name of the rmd file in the branch under `rmd_files`. Try your best to put the file name under the right tag. The class website should now be updated and show the content from the rmd file you just added to `_bookdown.yml`.
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/1-branch.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/2-branch.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/3-branch.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/4-yml.png" width="480">
</p>

2. In `.travis.yml`, add the package name in the rmd file in the branch under `r_github_packages`.
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/5-travis.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/6-travis.png" width="480">
</p>

3. In `DESCRIPTION`, add the package name in the rmd file in the branch under `Imports`.
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/7-Descr.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/8-Descr.png" width="480">
</p>

### 2.4 Travis Checklist

Navigate to `check` tab of a pull request. You see a green check mark if the `rmd` file in the request is compatible with the class website. Note that it may take a while for this automatic checking process. 

<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/check-1-travis.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/check-travis-2.png" width="480">
</p>


### 2.5 Merge the request

1. Merge the request. 

2. Go to [the website](https://jtr13.github.io/cc19/) to see if it's working, You have to clear cache before refreshing the website page to see this. If anything goes wrong, revert the merge and repeat step 2.3.1. 

## 3. Merge Chapters

There may only be less than 10 lines in some submissions as they link their contributions to outside source, and these chapters should be merged together. 

