# SkillSwitch Claude Code плагині

SkillSwitch интерфейсін Figma-да құрастыруға, тексеруге және вебте іске асыруға арналған дизайн ережелері. Плагинде Claude дағдысы, компоненттер, иконкалар және токендер анықтамалығы бар.

## GitHub-қа жүктеу

1. [GitHub-та `skillswitch-plugins` репозиторийін жасаңыз](https://github.com/new). Тапсыру шартына қарай көрінуін таңдаңыз. Төмендегі терминал қадамдарын қолдансаңыз, репозиторийді бос жасаңыз.
2. Папка ішіндегі `.claude-plugin`, `plugins` және `README.md` файлдарын репозиторийдің түбіріне жүктеңіз. GitHub вебінде **Add file → Upload files** опциясын қолданыңыз. Жасырын `.claude-plugin` қалтасының репозиторийде барын тексеріңіз. [GitHub файл жүктеу нұсқаулығы](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
3. Репозиторий бетінен `https://github.com/USERNAME/skillswitch-plugins` пішініндегі сілтемені көшіріңіз. `USERNAME` орнына сіздің GitHub атыңыз тұрады.

Терминал пайдалансаңыз, архивті ашып, ішіндегі `skillswitch-plugins` қалтасынан іске қосыңыз. `USERNAME` мәнін өз аккаунт атыңызға ауыстырыңыз.

```sh
git init -b main
git add .
git commit -m "Add SkillSwitch Claude Code plugin"
git remote add origin https://github.com/USERNAME/skillswitch-plugins.git
git push -u origin main
```

## Claude Code-та орнату

Төмендегі командаларда `USERNAME` мәнін репозиторий иесінің GitHub атымен ауыстырыңыз.

```text
/plugin marketplace add USERNAME/skillswitch-plugins
/plugin install skillswitch@skillswitch-plugins
```

Claude Code-та плагинді орнатып, қажет болса `/reload-plugins` іске қосыңыз. Дағдыны тікелей шақыру командасы — `/skillswitch:skillswitch-design-system`. Жабық репозиторий үшін GitHub-та оқу құқығы және Git аутентификациясы қажет. [Claude Code плагин нұсқаулығы](https://code.claude.com/docs/en/plugins/install)

## Figma-мен жұмыс

Жаңартылған `SkillSwitch-Design-System-Responsive.fig` файлын Figma-ға импорттаңыз. Figma-да экран құрастыру үшін Claude-ты Figma-ға қосып, импортталған файлдың сілтемесін беріңіз. Компоненттерді атауымен іздеуге арналған деректер плагиннің анықтамалықтарында бар. Жарияланған кітапхана кілттерін қолжетімді Figma файлынан тексеріңіз.

[SkillSwitch SKILL.md](plugins/skillswitch/skills/skillswitch-design-system/SKILL.md)
