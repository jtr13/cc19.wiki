Welcome to the cc19 wiki!

# Pull Request Management Workflow

This tutorial describes the entire workflow of pull request management. Students create pull requests with their project from their branches and our job is to merge them to the master branch if all requirements are met or request changes otherwise. Refer to the submission instructions on the class website for more information regarding the Bookdown structure.

There are two main steps before any pull request is merged into the master branch.

## 1. Tagging and assigning

Three maintainers are in charge of this step. Their job is to tag a pull request with its type and content labels. Then, they assign the labeled request to one of the 11 maintainers–called 'assignee'–for step two.

## 2. Requirement checking and request handling 

There are certain checks that a pull request needs to pass before it can be merged into the master branch.

### 2.1 Submission requirements
Here is a quick check list. Refer to the class website for thorough details.
1. There must be exactly 1 `#` on the project name line (i.e. first line).
2. The second line must be blank (the content starts from the third line).
3. There must not be any `html` files in the pull request
4. Additional resources must be in `resources/`

### 2.2 Travis Checklist

Navigate to `check` tab of a pull request. You see a green check mark if the rmd file in the request is compatible with the class website. Note that it may take a while for this automatic checking process. 

<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/check-1-travis.png" width="480">
</p>
<p align="center">
<img src="https://github.com/Yingyu-Cao/cc19/blob/master/check-travis-2.png" width="480">
</p>

### 2.3 Response

You will either merge a pull request or request a change.

#### 2.3.1 Request a change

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

#### 2.3.2 Merge the request

If everything looks good (yay), let's merge it!

In `_bookdown.yml`, add the name of the rmd file in the branch under `rmd_files`. Try your best to put the file name under the right tag. The class website should now be updated and show the content from the rmd file you just added to `_bookdown.yml`. You have to clear cache before refreshing the website page to see this. AND DONE!!





