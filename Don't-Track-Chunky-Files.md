When you track a file with Git,
be wary of its file size.

This doesn't really matter for certain things like source code,
where even if there were a hundred thousand lines of code in this whole project,
this would only roughly amount to `100,000 * 100 bytes = 10 megabytes` of space, assuming 100 bytes per line.

However, for things like 3D models,
especially uncompressed formats like STEP and STL,
a complicated model might be on the order of 50 megabytes or larger.
If this is the case,
see if there's a way to trim down the fat
(e.g. reducing the complexity of the STEP model by opening your favorite CAD program and hide components and then re-export).

Why?
Because you should be kind to the other people here.
When you upload chunky files,
this means when they perform a fetch on the repository,
they'll be forced to download all your chunky files.
Don't waste their time and storage if you can.