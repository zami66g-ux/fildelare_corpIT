Vagrant.configure("2") do |config|
    config.vm.box = "oraclelinux/10-aarch64"
    config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/10-aarch64.json"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 1024
        vb.cpus = 1
    end

    config.vm.synced_folder ".", "/vagrant", disabled: true

    config.vm.define "nfs-server-iac" do |s|
        s.vm.hostname = "nfs-server-iac"
        s.vm.network "private_network", ip: "192.168.56.10"
        s.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end

    config.vm.define "nfs-client-iac" do |c|
        c.vm.hostname = "nfs-client-iac"
        c.vm.network "private_network", ip: "192.168.56.11"
        c.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
    config.vm.define "nfs-client2-iac" do |c|
        c.vm.hostname = "nfs-client2-iac"
        c.vm.network "private_network", ip: "192.168.56.12"
        c.vm.provider "virtualbox" do |vb|
            vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
        end
    end
end
