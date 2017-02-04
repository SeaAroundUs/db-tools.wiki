# Setup

You can set default parameters so that you do not need to re-enter credentials each time you open the program. **Note that it is not advisable that you set a default password. This should always be filled in manually.**

1) Open the Command Prompt (CMD) and in the parent directory, open the db.py file with an editor. For example, type: `notepad db.py` 

2) Search (CTRL-F) for this line: `self.add_data_entry(self.pane, self.db_server, "db_server", 55)`

- This is the line that prompts for the db_server in the UI

3) Add `self.db_server.set("sau-db-1.ck24jacu2hmg.us-west-2.rds.amazonaws.com")` before the line with db_server.

4) Add `self.db_name("sau_int")` before the line with db_name.

5) Add `self.db_username("sau_int")` before the line with db_username.

6) Save the file and exit. **Do not commit or push your modified file!**