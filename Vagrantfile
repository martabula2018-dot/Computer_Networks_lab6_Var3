# -*- mode: ruby -*-
# vi: set ft=ruby :

# Початок конфігурації Vagrant (версія API конфігурації "2")
Vagrant.configure("2") do |config|
  # Базовий box-образ операційної системи згідно з варіантом №3 (Ubuntu 24.04 LTS)
  config.vm.box = "bento/ubuntu-24.04"

  # Ім'я хоста всередині гостьової операційної системи
  config.vm.hostname = "lab8-vm"

  # Проброс порту 80 (HTTP всередині ВМ) на порт 8080 хостової машини
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # Спільна папка: поточний каталог проєкту на хості монтується в /vagrant у ВМ
  config.vm.synced_folder ".", "/vagrant"

  # Збільшений тайм-аут очікування завантаження ОС (актуально для Windows з Hyper-V/NEM)
  config.vm.boot_timeout = 600

  # Налаштування провайдера віртуалізації VirtualBox
  config.vm.provider "virtualbox" do |vb|
    # Назва віртуальної машини у списку VirtualBox
    vb.name = "lab8-vm"
    # Обсяг оперативної пам'яті для ВМ (1024 МБ)
    vb.memory = 1024
    # Кількість віртуальних процесорних ядер (1 vCPU)
    vb.cpus = 1
  end

  # Автоматичне налаштування (shell-provisioner) після запуску ВМ:
  # оновлення індексу пакетів та встановлення вебсервера Nginx
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y nginx
  SHELL
end
