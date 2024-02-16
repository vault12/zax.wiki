# How to set up custom Zax relay nodes on Digital Ocean

## 1. Start a new droplet with the pre-installed Ruby

* Navigate to the Digital Ocean dashboard and choose the appropriate project from the left menu.
* Click on _Create > Droplets_ to initiate the setup process.

![Screenshot 2024-02-16 at 11 22 56](https://github.com/vault12/zax/assets/1370944/b1dfd86f-63a5-49bb-939d-a2148bbe4a64)

* Under _Choose an Image_, select _Marketplace_ and then opt for the _Ruby On Rails_ image. Ensure it's the appropriate version (e.g., Version 7.0.4.2, OS Ubuntu 22.04).

![Screenshot 2024-02-16 at 11 24 53](https://github.com/vault12/zax/assets/1370944/5009c912-e256-4c48-8590-14572d98facf)

* For authentication, choose the _SSH Key_ option and select your preferred SSH key.
* Click _Create Droplet_ and patiently wait for the droplet to be provisioned.
* You can find more details about the package on the [Ruby on Rails Droplet](https://marketplace.digitalocean.com/apps/ruby-on-rails) page.

## 2. SSH into the Droplet

Once the droplet is ready, access it via SSH using the following command:

```bash
ssh root@your_droplet_ip
```

Replace `your_droplet_ip` with the actual IP address of your newly created droplet.

## 3. Install Redis

Install Redis on the server by following this [Digital Ocean guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-20-04). Here are the summarized steps:

* **Install Redis package**. Run `apt install redis-server`.
* **Update Redis configuration**. Edit `/etc/redis/redis.conf` and set the `supervised` directive to `systemd`.
* **Restart Redis service**. Run systemctl restart redis.service to apply the changes.

## 4. Install and configure Zax

* In the SSH console, sign in as the predefined **rails** user:

```bash
su - rails
```

* Clone the Zax repository, navigate into the directory and run the script to install dependencies:

```bash
./install_dependencies.sh
```

* Whitelist your hostname for production use

By default, Rails 6 applications reject all requests that are not made to the configured host. So you need to modify the production configuration file `config/environments/production.rb` and add the following line to allow access to the app from your host:

```ruby
config.hosts << "zax.example.com" # use your host name
```

* Enable Zax Dashboard to serve as frontend (optional)

If you want to access Zax Dashboard for a convenient UI, comment out line 60 in the production configuration file (`config/environments/production.rb`). This will let Ruby server serve files from `public/` directory:

```ruby
# config.public_file_server.enabled = ENV["RAILS_SERVE_STATIC_FILES"].present?
```