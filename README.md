# HCAI Lab Display Board

A portrait display board for the Human-Centered AI Lab at NTNU Gjøvik. Open `index.html` in a browser to preview the complete board offline.

## Publish on GitHub Pages

1. Unzip the package at the root of your GitHub repository. Include the hidden `.github` folder so GitHub can find the workflow.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the source.
3. Commit and push to the repository’s default branch. If the files are already committed, use **Actions → Deploy HCAI display board → Run workflow** and select the default branch.
4. Open the deployment URL listed in the workflow run or in **Settings → Pages**.

GitHub Actions deploys the board after pushes to the default branch. Each deployment publishes only `index.html`.

## Run and update the board

- Press **F** for full screen, **Space** to pause or resume, and the **arrow keys** to move between slides.
- Each `<section class="slide …">` in `index.html` is one slide. Its `data-seconds` value sets the display time. Rearrange the sections to change the order. Leave the first slide visible in the markup and add `hidden` to subsequent slides.
- The board includes selected LinkedIn posts as snapshots. Add or edit slides in `index.html` and commit the changes to publish an update. Reload the display browser to pick up the new version.
- The HCAI logo comes from the [lab’s NTNU page](https://www.ntnu.edu/hcai/). The department logo comes from the [NTNU Department of Design’s LinkedIn banner](https://no.linkedin.com/company/institutt-for-design).
