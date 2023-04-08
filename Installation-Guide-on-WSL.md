I'm tired of forgetting steps every time I have to do this for something, so let's spend a Saturday morning writing it all down!

# Prerequisites

You should use Windows Terminal for this, it'll make things like auto-opening to the correct directory a lot easier later
Ensure you have VSCode installed (on windows), with the WSL extension enabled. It will allow you to call VSCode from the Ubuntu command line but interact with it in Windows as usual.


# Installing WSL

Follow [this link](https://aka.ms/wslstorepage) to install the latest version of WSL from the Microsoft Store
- It won't work if have a running WSL, so either terminate all running instances or just reboot to be sure

# Installing Ubuntu

Once it's installed, search the Microsoft Store for Ubuntu and install the 22.04LTS release
![image](https://user-images.githubusercontent.com/100023145/230699841-0455dac9-22c8-430f-aa0c-0b958500daf7.png)

Open your new Ubuntu install from the start menu, and create a user account when prompted
![image](https://user-images.githubusercontent.com/100023145/230699944-e93f1a49-b66c-4d95-9664-b302768b564c.png)

Then type `cd /home/<your username here>` into the terminal to get to your user folder
Type `mkdir repos`, then `cd repos` to enter your newly created folder

To save time later, you'll want to set WSL to open to your repos folder with admin privileges on startup. Click the down arrow at the top of Windows terminal, then go to settings and scroll down to Profiles in the tab that appears. Edit your Ubuntu 22.04 LTS profile to start in your repos directory by setting the starting directory to '/home/<your username>/repos' and stop an annoying bug by changing the command line from Ubuntu 22.04.exe to 'C:\WINDOWS\system32\wsl.exe -d Ubuntu-22.04'. 
Save your changes.

![image](https://user-images.githubusercontent.com/100023145/230700847-463b5c81-3da1-4eae-b481-1e63b6d393b9.png)

Finally, scroll up to the 'Startup' tab at the top of options and set 'Ubuntu 22.04 LTS' as your default profile, then save

![image](https://user-images.githubusercontent.com/100023145/230700350-673ef9f5-1fec-4d08-a7c2-e133fe66c3ac.png)

Now exit out of Windows terminal and re-open it to reboot WSL. You should open right into your repos directory. Run `sudo apt update && sudo apt upgrade` to get all the latest stuff downloaded, then `sudo apt install build-essential` to get some compilers etc. we'll need later.

# Installing Ruby

Install some key dependencies with `sudo apt install gcc make libssl-dev libreadline-dev zlib1g-dev libsqlite3-dev`

Clone the rbenv (a ruby version manager) repo with `git clone https://github.com/rbenv/rbenv.git ~/.rbenv`, then run the following commands one after the other to add it to your PATH (so you can call it with rbenv --whatever command)
```
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exit
```
The final one will exit your terminal, reopen it then install ruby-build to help compile your ruby versions with 
```
mkdir -p "$(rbenv root)"/plugins
git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
```

Check rbenv was installed correctly with `rbenv -v`, which should produce rbenv followed by a version number.
If it is, we're now ready to install Ruby 3.0.5, the version we're currently on (If it's not 2023, maybe check with Brett if this is still the right version). Enter `rbenv install 3.0.5 --verbose`, and settle in to wait for 10ish minutes. Maybe make yourself a nice cup of tea. Once it's done enter `rbenv global 3.0.5`, then exit and restart your terminal so it takes effect.

# Installing PostgresQL





# Working on the Project

From the directory which opens when you open WSL, type `cd db_prototype_v2` 
- or just 'cd d' then hit tab for autocomplete
Open the whole project in VSCode by entering `code .`
- The first time you do this WSL will install VSCode server to allow you to use VSCode in windows. This will stop the project opening, just run again after the server has been installed.
To view your changes live, just run `rails s` from the project directory




