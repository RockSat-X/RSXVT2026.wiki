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

First of all,
Git is a command-line program where you typically work with it directly within a terminal...

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9e1e6850-67d3-4273-93ce-055328a39431" width="600px"></kbd></p>&nbsp;


... but since I'm assuming a minimal software background for you,
we can instead use one of the many [GUI clients](https://git-scm.com/downloads/guis).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e1d3621e-be75-4edd-85c7-190debb1ab30" width="600px"></kbd></p>&nbsp;

The best of these options is [SmartGit](https://www.syntevo.com/smartgit/) because it's cross-platform and (more importantly) it's free! 
So go ahead and install it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a304cd3d-be88-46e3-aa01-d67517671600" width="600px"></kbd></p>&nbsp;

For this tutorial, I'll be choosing the standard style, but if you like to be a power-user, you can play around with different options later.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4e28b416-975f-4378-9807-0c259b766d45" width="600px"></kbd></p>&nbsp;


Select the following options:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/06e213ac-7bce-4068-bdbe-f375be8d8fb1" width="600px"></kbd></p>&nbsp;


Put in your GitHub name and email (if you don't have a GitHub account, [go ahead and make one](https://github.com/signup)).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/31a19fd2-b81c-4ccf-9ff3-1607d2c0c039" width="600px"></kbd></p>&nbsp;


SmartGit technically works on a license,
but it's free for us since they have a free license for non-commercial use.
For now, we don't have to worry about it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/630fce61-7b94-4681-ad09-4e708d05f0d3" width="600px"></kbd></p>&nbsp;


> [!NOTE]
> You might also get a pop-up about having to request an evaluation manually;
> just open the link and copy-paste the certificate.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/68f1287d-b7cf-4312-b3da-0fd544dd9b44" width="600px"></kbd></p>&nbsp;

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

> [!CAUTION]
> When you register SmartGit,
> the GUI layout will change dramatically.
> This is because [the free trial of SmartGit is what the commercial version looks like](https://stackoverflow.com/questions/76925908/startup-window-smartgit-wont-let-me-select-to-standard-workflow-oriented). 
> Be aware of this when you notice differences between your SmartGit and screenshots of SmartGit within this document.
> The exact procedure of how to do certain things like creating branches will also be slightly different,
> but there shouldn't be anything majorly different that you can't figure out with a little bit of Googling.

Select your privacy preferences if you like that kind of stuff.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/032ef349-b090-4e86-9451-5cac7883eadc" width="600px"></kbd></p>&nbsp;


Next, we clone the RSXVT2026 repository using the URL `https://github.com/RockSat-X/RSXVT2026`.
"Cloning" is Git-jargon for downloading an online repository to get a local copy onto your computer to work with.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/cc8350d7-93d2-4c79-bdd6-030315367537" width="600px"></kbd></p>&nbsp;


Select the following options:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7bb5b92a-3e97-4a6c-afcb-5647d85caed1" width="600px"></kbd></p>&nbsp;


Install the repository to your desired location.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/99097f1a-b24c-47bb-84b9-b2a1a2825f56" width="600px"></kbd></p>&nbsp;


After that, you should be blessed with a layout that look something like this.
Note that in the bottom-right corner,
we can go ahead and configure our GitHub access for SmartGit.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e58dd98f-2d7a-40bb-9204-b37c1e30f5ba" width="600px"></kbd></p>&nbsp;


For the sake of this tutorial,
I won't be using a master password,
and I won't judge if you don't too.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/84874d7d-f00a-4503-932d-3076fbff36aa" width="600px"></kbd></p>&nbsp;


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

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/28d83e24-144f-4702-b7bf-a26bab8112ae" width="600px"></kbd></p>&nbsp;


If you switch back to SmartGit,
you'll see that it recognizes that you've created a new file.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d5f1f447-cc46-4447-8747-185644ff545d" width="600px"></kbd></p>&nbsp;


We can go ahead and "stage" the work we've done so far.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c2bed419-0452-4297-af30-c61d364b02b3" width="600px"></kbd></p>&nbsp;


If you go back to the file you made and edit it once more,
SmartGit will also show that change.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/79c20d6c-083c-4b2c-a5b4-1991cbface33" width="600px"></kbd></p>&nbsp;


Alright, make sure you have all your work staged.
Now let's summarize what we've done in the commit message box and press "commit".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/445d8c88-7d5a-4ad0-8ffa-e793c2582ae7" width="600px"></kbd></p>&nbsp;


A "commit" is Git-jargon for a checkpoint;
you'd make a commit anytime you feel like you have reached a checkpoint in your work so far.
In fact, you can see the entire history of commits on this RSXVT2026 repository in that upper-middle panel.
It'll show who made the changes, where the changes are, when they did it, and why.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/cbb9b5f3-907f-4100-99fb-b4443e28f3fd" width="600px"></kbd></p>&nbsp;


Now the thing you have to realize is that your work so far is only local to your machine.
To actually upload your work online to GitHub,
we need to "push" your commits.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f1c56a9c-ad0f-43e8-b1d6-fa0a449732db" width="600px"></kbd></p>&nbsp;


However,
when you try to push your commits,
you should get the following error.
Note the `"Changes must be made through a pull request."` part.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/70e0f591-fb23-4be9-b151-110409e5f87b" width="600px"></kbd></p>&nbsp;


The reason why you get this error is because the `main` branch of the repository has this special rule
in place that requires everyone to have their commits reviewed before it can actually be merged into the `main` branch.
If it weren't for this rule,
then it'd be too easy for people to eventually end up with work that
conflict each other and trying to upload them to GitHub.

What we should've done instead is not made our commit directly on the `main` branch;
rather, we should've made our own branch to work on independently.

To do this, let's first undo the commit we just made;
don't worry, your work won't be deleted.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2d9a919b-7a1a-4c34-a455-a09add52c709" width="600px"></kbd></p>&nbsp;


Yes, we're sure!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/62e9d1d7-999a-4970-9d37-4c1d8d3a52d0" width="600px"></kbd></p>&nbsp;


We're back to the exact same state we were before we pressed the "commit" button.
Now we go ahead and create a new branch.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2c8c6ffa-9f5c-47bb-937e-c65fcf8a2711" width="600px"></kbd></p>&nbsp;


Our branch will be splitting off from `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c2c6e3dd-b2f7-4a5b-9a1f-cdce393e1c68" width="600px"></kbd></p>&nbsp;


We then give this branch a unique name.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/15f2169e-d600-419c-a31b-9a2857d33421" width="600px"></kbd></p>&nbsp;


We can now recommit.
Notice how it says it's committing to your new branch instead of `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/933ecb21-175a-484b-b9b6-3ed814aed89a" width="600px"></kbd></p>&nbsp;


We're now back to the commit tree of the repository which also shows our new branch splitting off from `main`.
We can now go ahead and push our commits to GitHub.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/03b3ca20-49f9-4562-9bb8-22863e780c36" width="600px"></kbd></p>&nbsp;


Might not look like much happened,
but the commit tree also reflects that the RSXVT2026 repository on GitHub (which goes by the nomenclature of `origin`)
is now up-to-date (denoted by the equal sign) with our local branch.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/975e8dfa-73b8-48d2-aabd-9ff5f706a533" width="600px"></kbd></p>&nbsp;


Anyways, let's check GitHub and see if that introduction file you made is now uploaded!
If you go to the `people` folder on the `main` branch,
you'll notice your introduction file is not there,
but if you switch to the branch you've made,
it is there.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/95fb290b-e467-406c-a240-b0bc13ebdfd5" width="600px"></kbd></p>&nbsp;


To merge your branch to `main`,
go ahead and create a [pull request](https://github.com/RockSat-X/RSXVT2026/pulls).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fd0474ab-eac3-42a8-8352-085ccdad2270" width="600px"></kbd></p>&nbsp;


You can give your pull request a title and description,
but the most important thing you need to configure are the reviewers to look over your work;
typically, this would be your team leads or chief engineers.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a0576142-2bc9-48cf-bc10-c5e49cd4cc6a" width="600px"></kbd></p>&nbsp;


From here,
a thread will be created where anyone can add comments to the discussion and your reviewers providing feedback.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d5f2d2f6-8407-48a9-971a-3bab7924533c" width="600px"></kbd></p>&nbsp;


Generally,
the protocol is that one of your reviewers will approve your pull request and allow your work to be merged into `main`,
but technically,
this isn't required.
The whole point of pull requests is to ensure at least some people are kept up-to-date with each other's work,
but the process of requiring at least one reviewer to approve your pull request can be bypassed if needed.
Of course, **only do this if you know what you are doing**.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/3fa8d749-1cba-4eca-8abc-f35d03bf54ef" width="600px"></kbd></p>&nbsp;


With your pull request merged,
you can go back to the `people` folder on GitHub and see that it is now both on your branch and the `main` branch too.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/29e57f58-40d7-4501-9602-20911f7ecfd3" width="600px"></kbd></p>&nbsp;


Because of this,
your local copy of the RSXVT2026 repository can be updated.
This is done by going back to SmartGit and performing a "pull".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2502fc9f-2345-4567-bf0c-0efc435a292c" width="600px"></kbd></p>&nbsp;


Now you can see that your branch has been merged into `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4ad8c4ea-aae7-41ef-b527-56697a0ce493" width="600px"></kbd></p>&nbsp;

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

> [!CAUTION]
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
> feel free to ask me (Phuc Doan) or make a ticket.

---

If you're on the electrical team,
please now go onto ["Onboarding the Development Environment"](https://github.com/RockSat-X/RSXVT2026/wiki/Onboarding-the-Development-Environment).
