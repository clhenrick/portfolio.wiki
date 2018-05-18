Welcome to the clhenrick portfolio wiki!

## Environment set up on a Mac

1. install rvm: https://rvm.io/rvm/security

    Note this part requires `gpg`

    ```
    bash rvm-installer stable
    source /Users/chrishenrick/.rvm/scripts/rvm
    ```

2. install Ruby
    
    ```
    rvm install 2.4.1
    rvm docs generate-ri
    ```

3. download rubygems: https://rubygems.org/pages/download

    ```
    unzip rubygems-2.7.7.zip
    cd rubygems-2.7.7
    ruby setup.rb --help
    ruby setup.rb
    ```

4. install jekyll and bundler

    ```
    gem install bundler jekyll
    ```

5. install required gems for portfolio site

    ```
    cd ~/projects/portfolio
    bundle install
    ```
6. create an ssh entry for the host 

    ```
    vim ~/.ssh/config

    Host <host_alias>
      User <username>
      HostName <ip_address>
      Port <port>
    ```

7. add the remote to git

    ```
    git remote add <remote_name> username@host_alias:projects/clhenrick.io.git
    ```