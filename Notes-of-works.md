  File.open("output.txt", "w") {|f| f.puts "Hello World!" }
-------------------------------------------------------------
The syntax is:

cat file >> file2
echo 'text to append' >> file2
printf "text to append\n" >> fileName


http://www.cyberciti.biz/faq/unix-linux-cat-append-text-to-a-file/
--------------------------------------------------------------
http://stackoverflow.com/questions/11287861/how-to-check-if-a-file-contains-a-specific-string-using-bash


grep -q "1.2.4.5" /home/balaji/Desktop/test.txt  && echo "yes" || echo "no"

grep -w "hi" /home/balaji/Desktop/test.txt  && echo "yes" || echo "no"

------------------------------------------------------------------
http://railsapps.github.io/rails-environment-variables.html
http://www.gotealeaf.com/blog/managing-environment-configuration-variables-in-rails
https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps

config/environments/production.rb

config.action_mailer.smtp_settings = {
  address: "smtp.gmail.com",
  port: 587,
  domain: "example.com",
  authentication: "plain",
  enable_starttls_auto: true,
  user_name: ENV["GMAIL_USERNAME"],
  password: ENV["GMAIL_PASSWORD"]
}

Option One: Set Unix Environment Variables

If you’re familiar with Unix, you’ve likely had experience setting environment variables. Unix environment variables are typically set in a file that is read when starting an interactive shell (the ~/.bashrc file for the bash shell).

Are you using a bash shell? Use echo $SHELL to find out. For a bash shell, using the Gmail example, edit the ~/.bashrc file and add:

export GMAIL_USERNAME="myname@gmail.com"
export IPALLOC_DATAPATH = "/home/balaji/Desktop/test.txt"
source ~/.bashrc
----------------------------------------------------------------------------------

http://www.icodeya.com/2013/10/ruby-on-rails-json-requests-tutorial.html


dot add on routes
--------------------
http://stackoverflow.com/questions/5369654/why-do-routes-with-a-dot-in-a-parameter-fail-to-match
http://stackoverflow.com/questions/5222760/rails-rest-routing-dots-in-the-resource-item-id
  get 'devices/(:id)' => 'devices#index', :constraints => { :id => /[0-9\-\.]+/ }

----------------------------------------------------------------------------

rails new innovaipalloc

rails g controller Devices index

rails g controller Addresses assign

rvmsudo rails s -p 8080

In config/boot.rb file edit
-----------------------------------
module DefaultOptions
  def default_options
    super.merge!(Port: 8080)
  end
end

Rails::Server.send(:prepend, DefaultOptions)