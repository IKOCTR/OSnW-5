# Лабораторная #5
Выполнил: Шмаль Константин Иванович ИЭ-25

<div align="center">
  
  # Задание 1: Настройка сети для двух виртуальных машин
  # 1. Создайте две виртуальные машины с Debian:
  <p> o	Настроил две виртуальные машины с установленной ОС Debian на своем хост-компьютере с помощью VirtualBox. </p>
  
  # 2. Настройте сети машин для взаимодействия:
  <p> o	Настроил сети машин используя режим Bridged Network, чтобы обе виртуальные машины могли "видеть" друг друга в одной сети. </p>

  # 3. Настройте сети машин для взаимодействия:

  # 4. Настройте сети машин для взаимодействия:

  # Задание 2: Настройка веб-сервера и клиента

  # 1. Установите веб-сервер:

  # 2. Создайте HTML-страницу:

  # 3. Проверьте доступность веб-сервера:

  # 4. Дополнительно:

  # Задание 3: Настройка NFS-сервера
  
  # 1. Установите NFS-сервер:
  
  # 2. Создайте общий каталог для экспорта:
  
  # 3. Настройте файл экспорта для NFS:
  
  # 4. Запустите NFS-сервер:
  
  # 5. Подключение к NFS с другой машины:
  
  # 6. Проверьте доступность:
  
  # 7. Дополнительно:
  
  # Задание 4: Настройка Samba-сервера для совместного доступа к файлам
  
  # 1. Установите Samba:
  
  # 2. Настройте общий каталог:
  
  # 3. Создайте общий каталог и настройте права:
  
  # 4. Перезапустите службу Samba:
  
  # 5. Подключитесь к общему ресурсу:
  
  # 6. Дополнительно:
  
  # Задание 5: Мониторинг сетевой активности
  
  # 1. Установите tcpdump:
  
  # 1. Установите tcpdump:
  
  # 1. Установите tcpdump:
  
  # Задание 6: Использование top для мониторинга работы системы:
  
  <p> o	Разрешил только SSH и HTTP/HTTPS. </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_1.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_2.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_3.png" />
  
  <p>o	Проверил настройки файрвола с помощью команд <strong>ufw status и iptables.</strong></p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_4.png" />

  
  # 2. Обеспечение безопасности системы:
  <p> o	Настроил автоматические обновления безопасности. </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_5.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_6.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_7.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_8.png" />
  <p> o	Установил и настроил инструмент <strong>fail2ban</strong> для защиты от брутфорс-атак. </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_9.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_11.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_10.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_12.png" />
  <p> <strong>ПРОВЕРКА fail2ban</strong></p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_13.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_14.png" />
  <!-- <div display="flex">
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_4.png" />
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_5.png" />
  </div> -->
  
  # 3. Управление файловыми системами:
  <p> o	Создал новый виртуальный диск и подключил его к системе. </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_15.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_16.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_17.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_18.png" />
  <p> o	Отформатировал диск в файловую систему <strong>ext4</strong> и смонтировал его в каталог <strong>/mnt/storage.</strong> </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_19.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_20.png" />
  <p> o	Настроил автоматическое монтирование диска при запуске системы.</p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_21.png" />
  
  # 4. Мониторинг дискового пространства:
  <p> o	Использовал команды <strong>du, df, lsblk, fdisk</strong> для анализа использования дискового пространства. </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_22.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_23.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_24.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_25.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_26.png" />
  <img width="70%" height="70%" alt="image" src="лаба4/4_27.png" />
  <p> o	Настроил автоматическое оповещение при достижении 80% использования дискового пространства (скрипт + cron) </p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_29.png" />
  <p aligh=center>1% - только для теста</p>
  <img width="70%" height="70%" alt="image" src="лаба4/4_30.png" />
  
</div>
