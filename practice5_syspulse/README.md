# Практика №5 — syspulse: сборка .deb, Nexus и APT

Проект подготовлен для Windows 11 + Docker Desktop + уже настроенного Windows self-hosted runner GitHub Actions.

## Что лежит в проекте

- `main.go` — программа syspulse версии 1.2.0 из задания.
- `go.mod` — модуль Go.
- `.github/workflows/publish-deb.yml` — автоматическая сборка, упаковка, публикация в Nexus и проверка установки через apt.
- Папка `dist` — сюда Workflow положит `.deb`.

## 1. Запустить Nexus в Docker

Открой PowerShell и выполни:

```powershell
docker run -d --name nexus --restart unless-stopped -p 8081:8081 -v nexus-data:/nexus-data sonatype/nexus3:3
```

Если контейнер `nexus` уже существует, не запускай команду повторно. Проверь его:

```powershell
docker ps -a
```

Посмотри логи и дождись готовности Nexus:

```powershell
docker logs nexus
```

Первый запуск может занять несколько минут. Начальный пароль администратора обычно находится в файле внутри контейнера:

```powershell
docker exec nexus cat /nexus-data/admin.password
```

Открой в браузере `http://localhost:8081`, войди пользователем `admin` и паролем из предыдущей команды. При первом входе Nexus предложит задать новый пароль и настроить доступ.

## 2. Создать hosted APT-репозиторий

В интерфейсе Nexus:

1. Открой **Server administration** (шестерёнка).
2. Перейди в **Repositories** → **Create repository**.
3. Выбери **apt (hosted)**.
4. Заполни:
   - **Name:** `syspulse`
   - **Distribution:** `stable`
   - **Component:** `main`
   - **Deployment policy:** `Allow` (если это поле доступно в выбранной версии Nexus).
   - **Version policy:** `Snapshot` (если предлагается выбор).
5. Нажми **Create repository**.

Адрес репозитория для APT: `http://localhost:8081/repository/syspulse/`.

## 3. Создать пользователя для публикации

В Nexus открой **Security** → **Users** → **Create local user**.

Создай пользователя, например `deployer`, и задай ему пароль.

Затем открой **Security** → **Roles**. Создай роль с правами для репозитория `syspulse`:
- `nx-repository-view-apt-syspulse-browse`
- `nx-repository-view-apt-syspulse-read`
- `nx-repository-view-apt-syspulse-add`
- `nx-repository-view-apt-syspulse-edit`

Назначь эту роль пользователю `deployer`. Если в твоей версии Nexus доступна готовая роль `nx-repository-view-apt-syspulse-admin`, можно назначить её вместо создания отдельной роли.

## 4. Загрузить проект в GitHub

1. Создай репозиторий на GitHub или открой репозиторий, где используешь self-hosted runner.
2. Распакуй архив проекта.
3. Скопируй **содержимое** папки `practice5_syspulse` в корень репозитория.
4. Убедись, что файл находится именно по пути `.github/workflows/publish-deb.yml`.
5. Закоммить и отправь файлы в ветку `release`.

Если ветки `release` ещё нет, в PowerShell в папке локального репозитория выполни:

```powershell
git switch -c release
git add .
git commit -m "Add syspulse Debian package pipeline"
git push -u origin release
```

Если ветка `release` уже существует, переключись на неё командой `git switch release`, затем выполни `git add .`, `git commit -m "Add syspulse Debian package pipeline"` и `git push`.

## 5. Добавить GitHub Secrets

В репозитории GitHub открой:

**Settings** → **Secrets and variables** → **Actions** → **New repository secret**.

Создай ровно три секрета:

| Name | Значение для Nexus на том же ПК |
|---|---|
| `NEXUS_HOST` | `localhost` |
| `NEXUS_USER` | `deployer` |
| `NEXUS_PASSWORD` | пароль пользователя `deployer` |

В `NEXUS_HOST` указывай только имя хоста или IP — без `http://` и без `:8081`. Если Nexus работает на другом компьютере, вместо `localhost` укажи IP этого компьютера, доступный с ПК раннера.

## 6. Запустить Workflow

1. Открой репозиторий на GitHub.
2. Перейди во вкладку **Actions**.
3. Открой **Build, Publish and Verify syspulse .deb**.
4. Нажми **Run workflow** → выбери ветку `release` → **Run workflow**.

Можно также запустить Workflow обычным `git push` в ветку `release`.

## 7. Проверить результат

В успешном запуске должны завершиться без ошибок шаги:

- `Build static Linux binary`
- `Package as Debian .deb`
- `Upload .deb to Nexus APT repository`
- `Verify installation through apt in clean Ubuntu`

В конце шага проверки ожидается строка:

```text
syspulse 1.2.0
```

Проверить артефакт можно так:

1. Открой конкретный запуск во вкладке **Actions**.
2. Прокрути страницу запуска вниз до раздела **Artifacts**.
3. Скачай `syspulse-deb` — внутри должен быть файл `syspulse_1.2.0_amd64.deb`.

В Nexus открой **Browse** → репозиторий `syspulse` и проверь, что пакет опубликован.

## Важные замечания

- Workflow рассчитан на Windows self-hosted runner с установленным и доступным Docker Desktop.
- Nexus должен быть доступен на порту `8081`.
- Для проверки из контейнера Ubuntu используется адрес `host.docker.internal`: он позволяет контейнеру Docker обратиться к сервису на Windows-хосте.
- В учебном варианте APT-источник подключается с `trusted=yes`, как в методичке. Для реального production-репозитория следует настроить подпись GPG.
- В Nexus выбранная политика `Snapshot` удобнее для повторных учебных запусков той же версии. Если используется `Release`, при повторной публикации той же версии Nexus может отклонить дубликат.
