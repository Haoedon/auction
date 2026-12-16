# Защита ветки и обязательный review

Правило branch protection настроено в форке `Haoedon/auction` для ветки
`develop`. Скриншоты настроек приведены в отчёте по лабораторной работе.

## Включённые требования

- Require a pull request before merging — включено.
- Require approvals — 1 обязательное одобрение.
- Dismiss stale pull request approvals when new commits are pushed — включено.
- Require review from Code Owners — включено.
- Require approval of the most recent reviewable push — выключено.
- Require status checks to pass before merging — выключено: Jenkins-сборка
  запускается отдельным job, но пока не публикует статус в GitHub.
- Do not allow bypassing the above settings — включено.
- Allow force pushes и Allow deletions — выключены.

Ветка `develop` защищена от прямых push и от merge без одобрения code owner.
Администратор форка также не может обойти эти правила.

## CODEOWNERS

Файл `.github/CODEOWNERS` дополнен владельцем `@Haoedon` для критичных
каталогов LR7:

```text
/ansible/ @Haoedon
/ansible/roles/ @Haoedon
/ansible/group_vars/ @Haoedon
/ansible/host_vars/ @Haoedon
/ansible/inventory/ @Haoedon
/ansible/playbooks/ @Haoedon
/ansible/Jenkinsfile @Haoedon
```

Таким образом, роли, шаблоны внутри ролей, inventory/host vars,
зашифрованные vault-файлы, playbook и Jenkinsfile требуют review
владельца кода.

## Процесс изменения

1. Изменения делаются в отдельной ветке.
2. Открывается pull request в `develop`.
3. До merge нужны одобрение code owner и успешные проверки.
4. Jenkins job `auction-lr7-ansible` выполняет
   `Lint → Syntax check → Check (dry-run) → Apply → Verify`.
5. Прямой push в `develop`, force push и удаление ветки запрещены.
