# DevOps_L06

# П07-1. Деплой веб-сервера с помощью role Ansible
1. Сделать role, которая устанавливает nginx c vhosts
2. Роль устанавливает nginx
3. Виртуальные сайты задавать параметрами роли (playbook/play/vars)

#Пример:
var:
sites:– mehmat.ru– fizfak.ru– etis.com
4. Для каждого vhost из шаблона index.html.j2 создавать индексный файл
5. Для каждого vhost из шаблона {{site}}.conf.j2 создавать конфигурацию веб-сервера
6. Проверка через curl или браузер с подменой DNS

# Структура будущей роли
<img width="571" height="371" alt="Снимок" src="https://github.com/user-attachments/assets/376aceb1-37f1-41b9-afea-ac3f12066459" />

# Наполнение роли:
1. шаблон конфигурации виртуального хоста roles/nginx-vhosts/templates/site.conf.j2
<img width="480" height="394" alt="Снимок000000" src="https://github.com/user-attachments/assets/0dca12ea-3357-4441-a42a-24158b538888" />

4. шаблон стартовой страницы roles/nginx-vhosts/templates/index.html.j2
5. хэндлер перезапуска сервиса roles/nginx-vhosts/handlers/main.yml
<img width="457" height="201" alt="Снимок0000" src="https://github.com/user-attachments/assets/21a38df9-4c66-4434-a3b4-b3989715e6bb" />

7. последовательные задачи в roles/nginx-vhosts/tasks/main.yml
<img width="578" height="968" alt="Снимок00000" src="https://github.com/user-attachments/assets/0b5968bd-c5a5-48b6-88b4-f12764d5325a" />


# Создание плейбука и запуск деплоя
<img width="586" height="46" alt="Снимок2" src="https://github.com/user-attachments/assets/9049682d-1d20-4ac5-aeb9-b055ce39f11a" />

<img width="931" height="720" alt="Снимок3" src="https://github.com/user-attachments/assets/b9135355-9581-40e0-b0b3-87511fe0183f" />
<img width="1032" height="792" alt="Снимок4" src="https://github.com/user-attachments/assets/9fa5e209-8574-45a8-9c5c-ca5da9a2342f" />
<img width="1199" height="432" alt="Снимок5" src="https://github.com/user-attachments/assets/240efab9-0cc5-441b-9bfa-44fe7107716e" />


# Проверка работы виртуальных хостов
<img width="583" height="422" alt="Снимок1" src="https://github.com/user-attachments/assets/53bfd6af-51ff-476d-a3a2-e6ea76d05697" />
