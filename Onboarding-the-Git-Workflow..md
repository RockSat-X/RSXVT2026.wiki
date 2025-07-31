On this page, we'll go over setting up your Git repository and exposing you to the very basic workflow of using version control.
This will not be a comprehensive article, but it'll give you the basic gist of how Git works.

> [!NOTE]
> If you're already familiar with Git,
> feel free to skip through most of this;
> just make sure to create your introduction file.

First of all,
Git is a command-line program where you typically work with it directly within a terminal,
but since I'm assuming a minimal software background for you,
we can instead use one of the many [GUI clients](https://git-scm.com/downloads/guis).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e1d3621e-be75-4edd-85c7-190debb1ab30" width="600px"></kbd></p>&nbsp;

The best of these options is [SmartGit](https://www.syntevo.com/smartgit/) because it's cross-platform and (more importantly) it's free! 
So go ahead and install it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a304cd3d-be88-46e3-aa01-d67517671600" width="600px"></kbd></p>&nbsp;

For this tutorial, I'll be choosing the Standard style, but if you like to be a power-user, you can play around with different options later.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4e28b416-975f-4378-9807-0c259b766d45" width="600px"></kbd></p>&nbsp;


Select the following options:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/06e213ac-7bce-4068-bdbe-f375be8d8fb1" width="600px"></kbd></p>&nbsp;


Put in your GitHub name and email (if you don't have a GitHub account, [go ahead and make one](https://github.com/signup)).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/31a19fd2-b81c-4ccf-9ff3-1607d2c0c039" width="600px"></kbd></p>&nbsp;


SmartGit technically works on a license,
but it's free for us since they have a free license for non-commercial use.
For now, we don't have to worry about it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/630fce61-7b94-4681-ad09-4e708d05f0d3" width="600px"></kbd></p>&nbsp;


Select your privacy preferences if you like that kind of stuff.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/032ef349-b090-4e86-9451-5cac7883eadc" width="600px"></kbd></p>&nbsp;


Next, we clone the RSXVT2026 repository.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c027dc6c-0643-4918-bfc9-f76239cac06b" width="600px"></kbd></p>&nbsp;


Select the following options:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7bb5b92a-3e97-4a6c-afcb-5647d85caed1" width="600px"></kbd></p>&nbsp;


Install the repository to your desired location.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/99097f1a-b24c-47bb-84b9-b2a1a2825f56" width="600px"></kbd></p>&nbsp;


After that, you should be blessed with a layout that look something like this:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5c924694-6bfb-456f-9c7d-fce4236a59b5" width="600px"></kbd></p>&nbsp;


To see the power of version control,
let's make a file where you introduce yourself to your fellow engineers.




---
---
---

Go through the installation process and create your GitHub account (if needed) and sign into the GUI with it.







<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b1a3cb16-5187-48d2-9848-e8e9eabe8f2a" width="80%"></kbd></p>

Next,
clone the RSXVT2026 project using its [GitHub URL](https://github.com/RockSat-X/RSXVT2026/).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/393c0bb3-0b14-461f-a700-5d0698641d59" width="80%"></kbd></p>

"Clone" is just Git-jargon for downloading a repository.
After Git is done downloading,
you should be greeted with the following page:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/768babab-e969-4c5c-8b94-d2db2707506d" width="80%"></kbd></p>

Create a text file of the form `{yourname}.md` in the `people` folder that's at the root of the project.
Go ahead and introduce yourself here to your fellow engineers.
Examples of things you can tell about yourself:

- Name (and if it's typical that people mispronounce your name, help them out here).
- Major.
- Past experience.
- Pets.
- Spice tolerance.
- Blood type.
- Siblings.
- Etc.

When doing this,
the GUI will detect that a new file was created.
After you're done writing,
go ahead and describe what you've done in the summary box.
You can optionally go into more details with the description box.

We're now almost ready to make a "commit".

> [!IMPORTANT]
> But before you make a "commit",
> it's best to make sure your copy of the repository is up-to-date.
> This is done by "fetching".
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/c1563039-1aaf-4448-8a12-59a6204b161e" width="80%"></kbd></p>
>
> If there were new commits made on the RSXVT2026 repository since you cloned it,
> you can "pull" them to be downloaded.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/65226a5a-db25-4a97-bcd3-cd1c7bcee447" width="80%"></kbd></p>
>
> There shouldn't be any conflict between the new commits
> and the changes you've made so far,
> but if there is one,
> see [Git Conflicts](#git-conflicts).

Go ahead and press the big blue "commit" button.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/232feae4-a9c0-4a33-b76a-22646c8f52f8" width="80%"></kbd></p>

> [!CAUTION]
> If you see a warning about not having write access,
> then this means you are not currently added as a collaborator of the RSXVT2026 repository.
> Contact a team lead to have you be added.
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/cf227d0e-f87b-4f6e-8712-b1269bf2c045" width="80%"></kbd></p>

A "commit" is another bit of Git-jargon for a checkpoint in your work.
Everything is still locally stored on your machine,
however,
so no one can see the new file you've created yet.
To upload it to GitHub for others to have access,
we "push" the commits.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fe1fc04e-179a-4435-bc87-997d2142239e" width="80%"></kbd></p>

However,
if you try to do so,
you'll get an error message about how "changes must be made through a pull request".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5b849b1e-4a27-4b4b-bfca-a3bb59df353b" width="80%"></kbd></p>

This is intentional.
The default branch of the repository,
called `main`,
is protected with the rule that no one can modify it
willy-nilly without first creating a "pull request";
what a pull request is will be explained later,
but for now,
know that it is just a barrier for quality control.

> [!CAUTION]
> If you instead get the following warning:
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/81a24654-a372-415f-969f-dcc96eaf8dc6" width="80%"></kbd></p>
>
> This means there were updates to the RSXVT2026 repository on the `main` branch
> since the time you clone the repository to your local machine
> (see [Git Conflicts](#git-conflicts)).
>
> You can learn how to resolve this conflict,
> but for the sake of onboarding,
> you can just start over by recloning the repository again
> and this time have better luck.

To get around this pull request,
we first undo our commit that we just did;
don't worry, this will not delete your work.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1c30456c-c27e-4e00-ac8c-251979703483" width="80%"></kbd></p>

We then make a new branch;
this is where we'll put our commit instead.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ff0516b6-f977-4421-84df-21f6082ea5b9" width="80%"></kbd></p>

Give your new branch a name;
what it is doesn't really matter just as long it's unique (e.g. `{yourname}-main`).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a536d7a4-cf3b-45e7-9071-bd674f99b324" width="80%"></kbd></p>

Select "Bring my changes to `{yournewbranch}`".

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/084467e3-1507-4698-a36e-31c4d2f471d8" width="80%"></kbd></p>

You can now redo the commit and this time it'll be on the new branch instead of the default `main` branch.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/72aadac4-e9a5-49dc-a8e5-d9e7342c8c6c" width="80%"></kbd></p>

Now you can finally upload your work online to GitHub;
since you made a new branch,
this is phrased as "publish branch",
but otherwise,
this is equivalent to the pushing operation we tried to do earlier.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c3e8f7e0-8bac-4b34-94d7-c2f2f2fae07f" width="80%"></kbd></p>

This time,
we shouldn't be getting any error about pull requests being required,
since the newly created branch you made wouldn't have the rule that `main` does.

You can see on GitHub
(and so do other people)
the introduction file you made.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/956d9865-ed94-40a3-aff6-be0117329841" width="80%"></kbd></p>

But remember,
this file is only on the branch you made but not on the default `main` branch (yet).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c2d8a0c0-13af-4b98-8db4-033ac6b90cf3" width="80%"></kbd></p>

To get it be on the `main` branch,
we perform a pull request.
Go to the "Pull requests" page of the RSXVT2026 repository.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/32e6c548-cf49-4b87-b42d-35ddbeb8f5ef" width="80%"></kbd></p>

When making a new pull request,
the difference between two branches will be shown.
Since we want to merge the branch you made into `main`,
make sure to indicate so.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/702dc726-b3cd-4623-81de-dfea8d93aa98" width="80%"></kbd></p>

Once you look over the changes and it all seems like what it should be,
go ahead and give your pull request a title and, if needed, a detailed description.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9ad1372f-0438-41eb-b7e7-d1c646152d02" width="80%"></kbd></p>

Once you published your pull request,
a thread is created where anyone can comment on it to create a discussion.
Additional things to be done for the pull request to help better categorize it
like labels (e.g. "bug", "documentation", etc.)
and assignees (e.g. anyone who'd be responsible for answering questions on the thread).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/871df4be-e25e-44a4-8b8a-b067c7f7855a" width="80%"></kbd></p>

The one you'd care most about are the reviewers you (or someone else) assign to the pull request.
They'll be the person that can offically approve your pull request
so your commits can be merged into the `main` branch of the RSXVT2026 repository.
The reviewers will typically be your team lead,
but need not be;
any of your fellow engineers can approve your pull request.

> [!CAUTION]
> That being said,
> you can also always sidestep the whole pull request procedure and merge directly into `main`. 
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/5d5f05f2-4dfd-4ccf-a8c0-21210f29ae5a" width="80%"></kbd></p>
>
> _**Do not do this unless you know what you are doing.**_
>
> Remember,
> the whole point of having a rule to enforce pull requests on the `main` branch
> is so your team leads can be kept-up-to-date with what has been done so far
> and ensure quality control.
> You don't want to be dealing with people's disorganized mess,
> do you?

Your reviewers might provide feedback
(e.g. "The code doesn't seem to execute at the right timer event...",
"Can you document somewhere the manufacturer number of the electronics box you used?").
If all goes well,
your reviewers will approve your commits and have them merged into `main`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/359371e9-792c-4ac3-8b1a-75c17a256ab9" width="80%"></kbd></p>

The new branch you created can also be deleted if its whole purpose was for the work you just did,
but you really don't need to do this.

Your introduction file can be found in its expected location on the `main` branch now.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/11d66c4a-7e09-4ab3-a729-82b87f1492ac" width="80%"></kbd></p>
