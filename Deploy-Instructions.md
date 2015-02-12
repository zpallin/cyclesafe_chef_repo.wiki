
# Setup

In order to deploy you will need to have done the following things:

1. Have ChefDK installed. Make sure knife is installed.
2. Have cyclesafe_chef_repo installed on your local machine.
3. Make an account on manage.chef.io.
4. Get invited to the cyclesafe group on manage.chef.io.
5. Receive the following keys and place them into the .chef/ directory:
⋅⋅* Generate a validation key for chef: "username.pem" usually.
⋅⋅** https://docs.chef.io/server_users.html Under "reset user key".
⋅⋅* Receive a copy of your cyclesafe validation key for your user.
⋅⋅** "cyclesafe.pem"
⋅⋅* encrypted_data_bag_secret from another team meber
⋅⋅** Please only send this through encrypted channels!!!! Airdrop works fine.
6. Copy .chef/knife_example.rb to .chef/knife.rb and make changes
⋅⋅* Where it says "insert_node_name_here" put your username. 
⋅⋅* Where it says "insert_client_key_name_here.pem" put the file name to your client key (username.pem).
7. Once this is all set up, test by running "knife node list" in the command line. You should see a node listed. If not, speak to @zpallin.