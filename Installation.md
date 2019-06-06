If you have not done so, create a development instance of ERPNext
(It can be a production server, with developer mode enabled)

1. Log on to your instance (Ideally a VM) using SSH
2. Copy the .git address of this repository (or the upstream repository from where this one is forked)
3. Change directory to the frappe-bench directory, and run this command:

`git clone https://github.com/sihaysistema/chart_of_accounts_builder.git`
4. Now, install the application:
bench --site [your-site-name-here] install-app chart_of_accounts_builder
5. Run a bench restart, migrate and build (just for fun)
6. Run this command to enable the web app in your server

`bench --site [your-site-name-here] execute chart_of_accounts_builder.utils.setup_charts`

7. Open your web browser to the IP address of your development server
8. Follow instructions to create your own chart of accounts.