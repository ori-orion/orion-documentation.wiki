# Running the Wiki Locally
GitHub Wikis are managed as stand-alone repos. Thus, you can clone the ORIon documentation wiki to your own machine and run it offline without any internet connection! This guide shows how you can set it up on your machine.

# Clone the ORIon Documentation Repo Wiki
`git clone https://github.com/ori-orion/orion-documentation.wiki.git`

If authentication fails, you may need to generate and configure your [GitHub Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

# Install Gollum and Dependencies
1. Follow [this guide](https://rvm.io/) to install Ruby
2. Install Ruby Full to install the development tools: `sudo apt install ruby-full`
3. Install Gollum via Gem: `sudo gem install gollum`

# Launch Gollum & View the Wiki
1. Open a terminal and navigate to the Wiki repo base directory
2. Launch Gollum: `gollum`
3. Open http://localhost:4567 in your browser

The menu bar doesn't work but you can search for pages via the top search bar

# Keeping Up To Date
The Wiki is contained in a repo. Thus, any changes made to the remote GitHub server will only be sync'd to your machine locally if you do the usual `git fetch` and `git pull` operations.