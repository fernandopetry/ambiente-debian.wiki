### :heavy_check_mark: Instalando

1. Garanta que sua BIOS esteja ativado a virtualização 
2. Instale o [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
3. Instale o [Vagrant](https://www.vagrantup.com/)


### :heavy_check_mark: Importando uma BOX HTTP
- https://vagrantcloud.com
- https://atlas.hashicorp.com/puppetlabs
- http://www.vagrantbox.es/

### :heavy_check_mark: Importando uma BOX via FILE
```BASH
# adicionar uma box
vagrant box add centos6x64pl /tmp/centos-65-x64-virtualbox-puppet.box 

# listar boxes
vagrant box list
```

### :heavy_check_mark: Iniciando a BOX
```BASH
# criar uma maquina, entre na pasta que deseja criar
$ vagrant init
```

*Configurando a BOX*, após a execução do `$ vagrant init` é criado no diretorio um arquivo chamado *Vangrantfile* e é este arquivo que vamos configurar.

```
VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|

      config.vm.network "forwarded_port", guest: 80, host: 8080

      # daqui para baixo é opcional
      config.vm.hostname = "apache.hacklab"
      config.vm.box = "centos6x64"
      config.vm.network "private_network", ip: "192.168.200.20"
      config.vm.synced_folder "/Users/gutocarvalho/vagrant/projects/meuprojeto", "/srv/sites"

      config.vm.provider "virtualbox" do |virtualbox|
          virtualbox.customize [ "modifyvm", :id, "--cpus", "1" ]
          virtualbox.customize [ "modifyvm", :id, "--memory", "600" ]
      end
end
```



```BASH
# levanta a maquina virtual
$ vagrant up

# acessando via ssh
$ vagrant ssh

# encerrar a maquina
$ vagrant halt
```


### :heavy_check_mark: Exportando a BOX