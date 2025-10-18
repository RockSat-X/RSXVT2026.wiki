On this page, we'll go over setting up your Git repository and exposing you to the very basic workflow of using version control.
This will not be a comprehensive article, but it'll give you the basic gist of how Git works, a 30-minute read or so.

> [!IMPORTANT]
> Before you do this,
> make sure you've been added to this repository as a collaborator;
> if not yet, consult your local team lead.

> [!NOTE]
> If you're already familiar with Git,
> feel free to skip through most of this;
> just make sure to at least create your introduction file and do a pull-request.

> [!TIP]
> It's likely you'll have some questions about Git/SmartGit/GitHub,
> so let's set some terminologies straight so it'll be clear what it is that you're asking.
>
> - _**Repository**_: This is what Git calls a "project".
>
> - _**Git**_: The actual version control software we are using.
> It's mostly under-the-hood though,
> so you'll likely never see this program explicitly in action
> unless you work in a shell or SmartGit shows you an error message from Git.
>
> - _**SmartGit**_: A GUI wrapper around Git to make Git more user-friendly to use.
>
> - _**GitHub**_: The website that hosts our repository online.
> Think repositories is to videos as GitHub is to YouTube.
>
> - _**Commit**_: A "unit of work" that was done to the repository.
> All commits you make are local to your machine until you push them.
>
> - _**Push**_: Upload all your local commits to GitHub.
> This makes the RSXVT2026 repository on GitHub be up-to-date with your local copy of the RSXVT2026 repository.
>
> - _**Pull**_: Download all the new commits from GitHub.
> This makes your local copy of the RSXVT2026 repository be up-to-date with the RSXVT2026 repository hosted on GitHub.
>
> We'll go over these terms more later on.


First of all,
Git is a command-line program where you typically work with it directly in a terminal...

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9e1e6850-67d3-4273-93ce-055328a39431" width="600px"></kbd></p>&nbsp;



... but since I'm assuming minimal software background for you,
we can instead use one of the many [GUI clients](https://git-scm.com/downloads/guis).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e1d3621e-be75-4edd-85c7-190debb1ab30" width="600px"></kbd></p>&nbsp;







The best of these options is [SmartGit](https://www.smartgit.dev/download/preview/) because it's cross-platform and, more importantly, it's free!
For this tutorial,
we'll be using SmartGit version 25.1 (which, as of writing, is still in the preview stage).
So go ahead and download the installer.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c5b64c98-cb96-4915-9896-c6fcc7eb4e44" width="600px"></kbd></p>&nbsp;





Click whatever buttons is needed to get the installation wizard to do its thing.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/33460625-5478-453d-bc18-1be4ca12a31b" width="600px"></kbd></p>&nbsp;





For this tutorial,
I suggest starting off with the *Standard (workflow oriented)* style.

> [!IMPORTANT]
> If you're not using version 25.1 or later,
> then this option will be available for you to select,
> but as soon as you register a license,
> SmartGit will revert to a different UI!
> This is because the standard style is only available for commercial licenses,
> a decision that was changed in version 25.1.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f3e23be0-2c48-41ed-976f-f3708d562415" width="600px"></kbd></p>&nbsp;



If you're given this page, select the following options:


<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ae77f356-f339-4f5f-98a4-8cd45be6e9c5" width="600px"></kbd></p>&nbsp;









Put in your GitHub name and email (if you don't have a GitHub account, [go ahead and make one](https://github.com/signup)).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2d1a2197-2282-4823-b380-619ccdf1db3d" width="600px"></kbd></p>&nbsp;






For now, we don't have to worry about registering for a license.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5f96a2ea-cc5f-4872-935f-2c5d2ff96cce" width="600px"></kbd></p>&nbsp;



> [!IMPORTANT]
> You might also get a pop-up about an expired evaluation
> either at the end of the setup or a month later.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/52e9f45b-d11b-4cf4-a224-c0550c0616d5" width="600px"></kbd></p>&nbsp;
>
>
> In this event, it's time to [register for a non-commerical license](https://www.syntevo.com/register-non-commercial/#academic).
> I suggest filling out the "educational institution" form.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/e01054d0-377c-472f-b02c-d55afb95cb53" width="600px"></kbd></p>&nbsp;
>
> It's best to do this well before your evaluation dries up because it takes up to 3 business days to get the license.




Select your privacy preferences if you like that kind of stuff.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ba88b486-51ff-40bd-a3b1-c55df3d7a94f" width="600px"></kbd></p>&nbsp;






> [!NOTE]
> You might get a pop-up about how SmartGit failed to connect to a website.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/50e29426-f325-45ca-94ae-3167b86d9158" width="600px"></kbd></p>
>
> I'm pretty sure this is just because SmartGit is currently undergoing a migration right now.
> For now, just skip.





Next, we clone the RSXVT2026 repository using the URL `https://github.com/RockSat-X/RSXVT2026.git`.
"Cloning" is Git-jargon for downloading an online repository to get a local copy onto your computer to work with.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7236fa56-aee5-4918-9c4f-1799ddb9b9d8" width="600px"></kbd></p>&nbsp;



Select the following options:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/bb285c1d-e818-4ec8-b76e-310681e2c5a7" width="600px"></kbd></p>&nbsp;




Install the repository to your desired location.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c11135f5-f3b1-47c7-a6dc-f769c2d3cf4a" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> If you don't set the location,
> remember that the default path (on Windows) that SmartGit will download the Git repository to is `C:\Users\<YOUR_NAME>\Git-projects\RSXVT2026`!



After that, you should be blessed with a layout that look something like this.
Note that in the bottom-right corner,
we can go ahead and configure our GitHub access for SmartGit.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/118e3555-90ae-4002-8d23-11c9db26d5bc" width="600px"></kbd></p>&nbsp;




For the sake of this tutorial,
I won't be using a master password,
and I won't judge if you don't too.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5deb5548-b70c-4541-bd36-805d38b93846" width="600px"></kbd></p>&nbsp;




Go ahead and generate a token which should open a page to your browser to log into GitHub.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/801613c3-dbc4-488d-af18-b0b330276318" width="600px"></kbd></p>&nbsp;


Once you've logged in,
you can give SmartGit permissions to have access to your GitHub account.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e485d313-93a8-4cc9-b270-282c7d1a6f41" width="600px"></kbd></p>&nbsp;


With that,
you can go ahead and continue.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/33c246f5-1a6f-4135-b7d2-9cefa17c7651" width="600px"></kbd></p>&nbsp;


To see the power of version control,
let's make a file where you introduce yourself to your fellow engineers.
Put this introductory file in the `people` folder that's at the root of the repository.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7f9cfa46-d1a1-4b6f-8486-62307db6b1d7" width="600px"></kbd></p>&nbsp;





If you switch back to SmartGit,
you'll see that it recognizes that you've created a new file.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f5ce0926-fdc4-40ff-a5c0-3f1ce5b98e5b" width="600px"></kbd></p>&nbsp;




We can go ahead and "stage" the work we've done so far.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5e87fc0d-17cc-4604-969d-ee77dbd0b7f4" width="600px"></kbd></p>&nbsp;





If you go back to the file you made and edit it once more,
SmartGit will also show that change.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dcbc3923-b41c-4d76-b4a0-38ff282ba8c3" width="600px"></kbd></p>&nbsp;






Alright, make sure you have all your work staged.
Now let's summarize what we've done in the commit message box and press "commit".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b8daf14c-a627-4610-807a-a5d03a641e07" width="600px"></kbd></p>&nbsp;






A "commit" is Git-jargon for a checkpoint;
you'd make a commit anytime you feel like you have reached a checkpoint in your work so far.
In fact, you can see the entire history of commits on this RSXVT2026 repository in that upper-middle panel.
It'll show who made the changes, where the changes are, when they did it, and why.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1047013e-52e5-4dd6-a61f-302c19551a0a" width="600px"></kbd></p>&nbsp;








Now the thing you have to realize is that your work so far is only local to your machine.
To actually upload your work online to GitHub,
we need to "push" your commits.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2322a610-c35d-4140-92b6-6b9c421efd76" width="600px"></kbd></p>&nbsp;

> [!CAUTION]
> If you get the error message that look something like this:
> ```
> remote: Permission to RockSat-X/RSXVT2026.git denied to {YOUR_NAME}.
> fatal: unable to access 'https://github.com/RockSat-X/RSXVT2026.git/': The requested URL returned error: 403
> SmartGit failed to access the GitHub repository with auto-generated credentials.
> Please check your GitHub Hosting Provider configuration in the Preferences and re-generate the token, if necessary. 
> ```
> This means you are not a collaborator of the RSXVT2026 repository yet.
> Contact your local team lead to have you invited
> and make sure to go into your GitHub account's email to accept the invitation.



However,
when you try to push your commits,
you should get the following error.
Note the `"Changes must be made through a pull request."` part.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/91b311dd-c2b0-4f44-859e-c81638fd6cc1" width="600px"></kbd></p>&nbsp;




The reason why you get this error is because the `main` branch of the repository has this special rule
in place that requires everyone to have their commits reviewed before it can actually be merged into the `main` branch.
If it weren't for this rule,
then it'd be too easy for people to eventually end up with work that
conflict each other and trying to upload them to GitHub.

What we should've done instead is not made our commit directly on the `main` branch;
rather, we should've made our own branch to work on independently.

To do this, let's first undo the commit we just made;
don't worry, your work won't be deleted.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/cb378725-33e0-44e2-82cb-263939c6c7fc" width="600px"></kbd></p>&nbsp;




We're back to the exact same state we were before we pressed the "commit" button.
Now we go ahead and create a new branch.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8c978069-853f-480d-87fc-45c49a410487" width="600px"></kbd></p>&nbsp;




Our branch will be splitting off from `origin/main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/132a5f91-0b17-4764-b7e8-2416184e1a24" width="600px"></kbd></p>&nbsp;




We then give this branch a unique name.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9915e7f9-6eb6-480b-aa8c-7688de47b325" width="600px"></kbd></p>&nbsp;




We can now recommit.
Notice how it says it's committing to your new branch instead of `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ddcd6e81-a794-4253-8dd7-b270db81c4ae" width="600px"></kbd></p>&nbsp;




We're now back to the commit tree of the repository which also shows our new branch splitting off from `main`.
We can now go ahead and push our commits to GitHub.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c6573793-6ac9-4afc-8aa7-5eee14bfadc7" width="600px"></kbd></p>&nbsp;






Might not look like much happened,
but the commit tree also reflects that the RSXVT2026 repository on GitHub (which goes by the nomenclature of `origin`)
is now up-to-date (denoted by the equal sign) with our local branch.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e46de448-2279-48a4-bb12-332bbbba63af" width="600px"></kbd></p>&nbsp;






Anyways, let's check GitHub and see if that introduction file you made is now uploaded!
If you go to the `people` folder on the `main` branch,
you'll notice your introduction file is not there...

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1e24d02e-7ad9-4471-89f6-2081b22c3d63" width="600px"></kbd></p>&nbsp;


... but if you switch to the branch you've made,
it is there.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5abf4d8e-7d4d-4939-a875-950f302b51f8" width="600px"></kbd></p>&nbsp;




To merge your branch to `main`,
go ahead and create a [pull request](https://github.com/RockSat-X/RSXVT2026/pulls).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/056a86fb-d044-4d8e-8a0f-e392933ff3ba" width="600px"></kbd></p>&nbsp;




You can give your pull request a title and description,
but the most important thing you need to configure are the reviewers to look over your work;
typically, this would be your team leads or chief engineers.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/de1ad8ff-0efd-4a47-9e5b-97da5ded2854" width="600px"></kbd></p>&nbsp;




From here,
a thread will be created where anyone can add comments to the discussion and your reviewers providing feedback.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/94898585-bcc1-44d5-a716-fdf74d5ca494" width="600px"></kbd></p>&nbsp;



> [!CAUTION]
> Generally,
> the protocol is that one of your reviewers will approve your pull request and allow your work to be merged into `main`,
> but technically,
> this isn't required.
> The whole point of pull requests is to ensure at least some people are kept up-to-date with each other's work,
> but the process of requiring at least one reviewer to approve your pull request can be bypassed if needed.
> Of course, **only do this if you know what you are doing**.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/3aaff6bb-8faa-4ebd-91ee-bbd6f357e04b" width="600px"></kbd></p>&nbsp;
>
> If you want, you can press the big red button just for this tutorial; otherwise, I'll swing by and approve it myself.



With your pull request merged,
you can go back to the `people` folder on GitHub and see that it is now both on your branch and the `main` branch too.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/05c8649f-c6f9-4ffe-9f6b-3654528e0cb3" width="600px"></kbd></p>&nbsp;




Because of this,
your local copy of the RSXVT2026 repository can be updated.
This is done by going back to SmartGit and performing a "pull".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f9ddaf73-f433-4d68-b963-9c7ed097ea30" width="600px"></kbd></p>&nbsp;




Now you can see that your branch has been merged into `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f7a6ce6a-c9ec-48e4-a151-1c4216a19f0c" width="600px"></kbd></p>&nbsp;



Now onto some rule of thumbs.

---

### When should I make a commit?

Commits should be small, focused, and be able to be sufficiently described with a single sentence summary:

   - `"Fixed a typo."`
   - `"Patched a bug with the serial communication where it wasn't properly initialized."`
   - `"Routed the PCB."`
   - `"Starting on first draft of a SolidWorks part."`

A single commit where `"12 new files were made, 23 files changed, and 2 files deleted"` is probably a very bad commit.

Commits are very powerful because if you ever want to "time-travel" to an older version of the repository,
you can do so by picking a past commit and checking it out,
but I'll leave this process as an exercise for the reader.

---

### When should I push my commits?

The ideal workflow with Git is that you make several local commits on your computer
(e.g. fixed some typos, adjusted part dimensions, added some documentation, etc.)
and when you feel like these commits are rock solid,
you can push them online to GitHub.

The reason why you shouldn't push every single commit you make immediately
is because it's a PITA to make any changes to your commits afterwards.

For instance,
if you make a typo in your commit message or if you forgot to add a file to a commit,
you can easily [amend](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) the last commit
instead of having to create an entirely new commit.

**_But this only works if the commits haven't been pushed online to GitHub yet!_**

Changing the commit history when the commits have already been pushed to GitHub
risks breaking other people's local clone of the RSXVT2026 repository.

Thus, push your commits when you're confident that they don't need to be amended.

---

### When should I make a pull-request?

Pull-requests are designed to specifically bring people up-to-speed with the work you've done so far,
but you don't need to do it every time you make a single commit and push it to GitHub,
nor does the work you're asking to be reviewed need to be entirely complete.

Good examples of pull-requests might be:

- `"Rough draft of SPI driver implementation."`
- `"Finished first revision of PCB."`
- `"Checked off some action items."`

And in each of these pull-requests,
we can catch any oversights,
ask for clarifications,
discuss some next steps,
etc.

I recommend you do a pull-request as often as you can so that your branch does not fall behind `main` too far.

---

Now for some important considerations.

> [!WARNING]
> It should be noted that the process of merging onto the `main` branch is very consequential.
> Because you should be working on your own branch,
> it's entirely possible that when you perform a pull in SmartGit,
> the `main` branch ends up being updated with new commits from other people.
> That new work won't be in your branch until you do some special things with SmartGit to merge and resync with `main`.
> This process is pretty technical,
> so I won't be describing it here,
> but SmartGit should make the process somewhat pain-free.
>
> If you need help with this,
> feel free to to make a ticket or ask on the Discord forums.

> [!WARNING]
> When you add files for Git to track,
> it'll mean that other people will have access to those files when you push your work to GitHub,
>
> _**BUT NOT ALL FILES SHOULD BE TREATED EQUAL**_.
>
> This means you _SHOULD NOT BE TRACKING FILES OF THE FOLLOWING_:
>   - ❌ Backup files.
>   - ❌ Cache files.
>   - ❌ Auto-generated temporary files.
>   - ❌ Build artifacts.
>   - ❌ Debug info.
>   - ❌ Personal settings/configurations.
>   - ❌ Any binary data that you do not understand.
>
> Some examples of things that might be _OK_ to track through version control:
>
> - ✅ Source code.
> - ✅ CAD parts, assemblies, materials, and such.
> - ✅ 3D models like STEP, STL, etc.
>
> If we get too careless,
> we'll end up with last year's Google Drive.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/3ad12526-1048-4682-a9b5-d23075bbcf86" width="600px"></kbd></p>&nbsp;
>
> Remember,
> kind engineers are the most productive engineers;
> take some time to review the files you are going to be pushing to GitHub.


> [!WARNING]
> When you track a file with Git,
> be wary of its file size.
>
> The folder containing the code for the main flight computer last year was a third of a gigabyte.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/928f0ae2-98e3-4161-8e3d-bd44ab2ad5c5" width="600px"></kbd></p>&nbsp;
>
> This could've been massively trimmed down if build artifacts weren't tracked by Git.
>
> For things like 3D models,
> especially uncompressed formats like STEP and STL,
> a complicated model might be on the order of 50 megabytes or larger.
> If this is the case,
> see if there's a way to trim down the fat
> (e.g. reducing the complexity of the STEP model by opening your favorite CAD program and hide components and then re-export).
>
> Why do this?
> Because you should be kind to the other people here.
> When you upload chunky files,
> this means when they perform a fetch on the repository,
> they'll be forced to download all your chunky files.
> Don't waste their time and storage if you can.

---

> [!TIP]
> To see (and avoid) mistakes that a lot of beginners new to Git make, check out [this pull-request thread](https://github.com/RockSat-X/RSXVT2026/pull/66).

If you're on the electrical team,
please now go onto ["Onboarding the Development Environment"](https://github.com/RockSat-X/RSXVT2026/wiki/Onboarding-the-Development-Environment).
