The following procedure outlines how to configure a globally accessible `fiddle` alias
on your machine.  This is how I interact with fiddle.sh on my machine. It allows me
to access fiddle.sh by simply entering `fiddle` from anywhere on your machine. In other
words, if you are like me and spend a lot of time on the command prompt, this procedure
frees from having to constantly go back to the scripts directory to interact with
the fiddle.sh script.  Its my first step towards a `fiddle.sh` CLI. The fiddle.sh script
provides a setup command to add this alias to your machine. The following procedure
will walk you through the `details`. 

 
1.  Open a terminal window
2.  In your home directory create a `github` directory
    
        mkdir github
    
3.  Clone the fiddle.sh repo to `github/house_master`

        git clone https://github.com/bradyhouse/house  github/house_master

3.  Run the mac bash setup command
        
        cd github/house_master/scripts; ./fiddle.sh setup mac bash;        

    It should produce the following output
  
        {{ ʕ・ɭ・ʔ }}
        
        ├────SETUP
        ├────INSTALL
        └──DONE ~ BASH INSTALLED SUCCESSFULLY.
        

4. Close and re-open a new terminal window

5. Verify that `fiddle` is now operational

        fiddle
        
   It should produce the following output
        
        {{ ʕ・ɭ・ʔ }}
        
        H o u s e
        oooooooooooo  o8o        .o8        .o8  oooo
         888       8  `"'        888        888   888
         888         oooo   .oooo888   .oooo888   888   .ooooo.
         888oooo8     888  d88   888  d88   888   888  d88   88b
         888          888  888   888  888   888   888  888ooo888
         888          888  888   888  888   888   888  888    .o
        o888o        o888o  Y8bod88P   Y8bod88P  o888o  Y8bod8P
        
        
        
        Nope ~ Incorrect number of arguments
        
        Usage:
        
        ./fiddle.sh "[c]" "[a1]" "[a2]" "[aN]"
        
        [c]	command. Valid types include:
        
        	"build"		Build (minify) a fiddle
        	"create"	Create a new fiddle
        	"combine"	Combine src files into an app.js file
        	"fork"		Fork an existing fiddle
        	"index"		Re-index a specific fiddle type
        	"list"		List the fiddles defined for a specific type
        	"publish"	Update/Synchronize the configured GITHUB_PUBLISH_REPO
        	"setup"		Setup the local machine
        	"start"		Start the fiddle web service process
        	"delete"	Delete an existing fiddle
        	"refactor"	Rename ("refactor") an existing fiddle
        	"test"		Invoke JsTestDriver for a given fiddle
        	"update"	Run npm-check-updates for a given fiddle or type
        	"emulate"	Startup the configured android emulator
        	"edit"		Modify a fiddle
        
        [a1-aN]	arguments. The arguments required by the
        	specified command. There can be up to 3 arguments.
        	To understand the arguments required by a specific
        	command execute the command with no additional
        	parameters.

 
The alias `fiddle` simply allows you interact with the `~/github/house_master/scripts/fiddle.sh`
script from anywhere on your system. Create / Delete / Start ... etc, effect the contents of
this directory.

    