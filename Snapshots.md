## Type 2 Slowly changing dimensions

Example Someone wants to change their email address from raheeb@airbnb.com to raheeb-new@airbnb.com how can we not only update but also keep a snapshot of the old data.

<img width="2561" height="989" alt="image" src="https://github.com/user-attachments/assets/4e361fb8-ecf7-4b91-aa76-dd3b34750062" />

As you can see from the image above when the new email address is changed dbt has 2 date columns one valid from and one valid to. If the email adress is unchanged valid to stays null

* Snapshots live in the snapshots folder
* Can be used with timestamp: Unique key and updated at field is needed in src model
* Check: Any change to a column or all columns will be picked up as an update

Execute snapshot yml files in the terminal as 'dbt snapshot' 

Check airbnb/snapshots/raw_hosts_snapshot.yml file in VS Code