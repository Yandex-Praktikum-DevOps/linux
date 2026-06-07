Поиск исходного кода выполняемого скрипта, который был удален

bash-скрипт /opt/script.sh с бесконечным процессом, в котором будет запись сообщения о текущем времени раз в секунду в файл /opt/my.log.

while true; do
  date >> /opt/my.log
  sleep 1
done 

Решение:

1) Когда файл удалён, но процесс работает, его код остаётся в памяти.
Найдем PID процессов, которые обращались к script.sh

pgrep -f "/opt/script.sh"

1596
1597
1598

поиск вернул 3 PID процессов, которые обращались к script.sh

2) найдем PID который выполняет удалённый скрипт:

sudo ls -la /proc/1596/fd/

total 0
dr-x------ 2 root root 11 Jun  7 12:11 .
dr-xr-xr-x 9 root root  0 Jun  7 12:11 ..
lrwx------ 1 root root 64 Jun  7 12:11 0 -> /dev/pts/3
lrwx------ 1 root root 64 Jun  7 12:16 1 -> /dev/pts/3
lrwx------ 1 root root 64 Jun  7 12:16 11 -> 'socket:[10642]'
lrwx------ 1 root root 64 Jun  7 12:16 2 -> /dev/pts/3
lr-x------ 1 root root 64 Jun  7 12:16 3 -> 'pipe:[10631]'
l-wx------ 1 root root 64 Jun  7 12:16 4 -> 'pipe:[10631]'
lr-x------ 1 root root 64 Jun  7 12:16 5 -> /etc/sudoers
lrwx------ 1 root root 64 Jun  7 12:16 6 -> 'socket:[10638]'
lrwx------ 1 root root 64 Jun  7 12:16 7 -> 'socket:[10639]'
lrwx------ 1 root root 64 Jun  7 12:16 8 -> /dev/tty
lrwx------ 1 root root 64 Jun  7 12:16 9 -> /dev/ptmx

sudo ls -la /proc/1597/fd/

total 0
dr-x------ 2 root root 12 Jun  7 12:16 .
dr-xr-xr-x 9 root root  0 Jun  7 12:11 ..
lrwx------ 1 root root 64 Jun  7 12:16 0 -> /dev/pts/3
lrwx------ 1 root root 64 Jun  7 12:16 1 -> /dev/pts/3
lrwx------ 1 root root 64 Jun  7 12:16 10 -> /dev/pts/4
l-wx------ 1 root root 64 Jun  7 12:16 11 -> 'pipe:[10134]'
lrwx------ 1 root root 64 Jun  7 12:16 12 -> 'socket:[10643]'
lrwx------ 1 root root 64 Jun  7 12:16 2 -> /dev/pts/3
lr-x------ 1 root root 64 Jun  7 12:16 3 -> 'pipe:[10631]'
l-wx------ 1 root root 64 Jun  7 12:16 4 -> 'pipe:[10631]'
lr-x------ 1 root root 64 Jun  7 12:16 5 -> /etc/sudoers
lrwx------ 1 root root 64 Jun  7 12:16 6 -> 'socket:[10638]'
lrwx------ 1 root root 64 Jun  7 12:16 7 -> 'socket:[10639]'
lr-x------ 1 root root 64 Jun  7 12:16 9 -> 'pipe:[10134]'

sudo ls -la /proc/1598/fd/

total 0
dr-x------ 2 root root  4 Jun  7 12:16 .
dr-xr-xr-x 9 root root  0 Jun  7 12:11 ..
lrwx------ 1 root root 64 Jun  7 12:16 0 -> /dev/pts/4
lrwx------ 1 root root 64 Jun  7 12:16 1 -> /dev/pts/4
lrwx------ 1 root root 64 Jun  7 12:16 2 -> /dev/pts/4
lr-x------ 1 root root 64 Jun  7 12:16 255 -> '/opt/script.sh (deleted)'

Скрипт найден. PID 1598.


3) Искомый PID 1598. Cчитаем код исполняемого (удаленного) скрипта c дискриптором 255:
sudo cat /proc/1598/fd/255

while true; do
  date >> /opt/my.log
  sleep 1
done

Задание выполнено.