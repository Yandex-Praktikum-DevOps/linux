# Исходный код для практических заданий расширенной программы


## Практика по спринту 3

Суть в том, что запущенный процесс держит удалённые файлы в файловом дескрипторе.  
Таким образом, существует жесткая ссылка (**hard link**), которая не даёт окончательно удалить файл.  
Пока существует **hard link**, **inode** удаляется и файл можно восстановить простыми средствами.  
Открытые процессом файлы находятся в директории `/proc/${pid}/fd/`  

Таким образом, требуется:
* найти процесс, запустивший скрипт
* найти файловый дескриптор, удерживающий файл
* прочитать содержимое файлового дескриптора

Ниже приведён пример решения задачи.

Для запуска требуется скопировать код в файл и запустить с повышенными правами.

```shell

log_info() {
    echo -e "[\\e[1;94mINFO\\e[0m] $*"
}

log_error() {
    echo -e "[\\e[1;91mERROR\\e[0m] $*"
}

check() {
    if ! eval "$1"; then
        log_error "$2"
    else
        log_info "$3"
    fi
}

recover() { 
    lsof 2>/dev/null | grep "$1 (deleted)" | head -1 | while read c pid u fd rest; do 
      echo "recover file \"${2:-$1}\" from process \"${pid}\" with fd \"${fd%[a-z]}\""
      cp "/proc/${pid}/fd/${fd%[a-z]}" "${2:-$1}"
    done
}

log_info "1) Создание скрипта"
MY_SCRIPT=/opt/script.sh

cat > "$MY_SCRIPT" <<'EOF'
while true; do
  date >> /opt/my.log
  sleep 1
done
EOF
cat "$MY_SCRIPT"
chmod +x "$MY_SCRIPT"
log_info "2) Запуск скрипта отдельным процессом"
setsid  "$MY_SCRIPT"

log_info "3) Удаление исходника"
rm -f "$MY_SCRIPT"

log_info "4) Проверка наличия процесса"
PROC_COUNT=$(ps aux | grep "$MY_SCRIPT" | grep -v grep | wc -l)
check "[ $PROC_COUNT -ge 1 ]" "Процесс не найден" "Найдено $PROC_COUNT процессов"

log_info "5) Восстановление файла по имени"
recover "$MY_SCRIPT"

log_info "6) Проверка восстановленного скрипта"
cat "$MY_SCRIPT" || { log_error "Не удалось прочитать восстановленный файл"; }

log_info "6) Уборка"
pkill -f "/opt/script.sh"
rm -f "$MY_SCRIPT"

```

