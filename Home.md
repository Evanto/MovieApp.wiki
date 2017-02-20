This app worked fine on Windows. However, when I cloned the repo under Vagrant on Ubuntu and ran the server, I saw an error on the localhost:3000:
<p>**ActiveRecord::PendingMigrationError**</p>
**migrations are pending. To resolve this issue, run: bin/rails db:migrate RAILS_ENV=development**

Because of this bug rake db:seed din´t work (while rake db:migrate was fine), so no database in the views. 

The solution that helped:
* `rake db:drop`
* `rake db:create`
* `rake db:schema:load`
* `rake db:migrate`
* `rake db:seed`
* `rails s`

After that my db was back, up and running and visible on the pages.