# Instalace

## ChatGPT Plus – použití bez čekání na publikaci
Vytvoř soukromý projekt Přijímačky. Do jeho instrukcí vlož obsah skills/cermat-ai-coach/SKILL.md; přidej soubory references a případně dashboard. Pokud tvoje rozhraní podporuje Drive, zvol soukromou složku pro data. Projekt může být dostupný i na jiných zařízeních; schopnosti prohlížeče a zápisu se mohou lišit. Samostatný cloudový skill není obecně dostupný všem tarifům Plus.

## ChatGPT desktop / Codex – lokální plugin
Klonuj tento repo. V režimu Work nebo Codex požádej @plugin-creator (v Codexu případně $plugin-creator), aby existující kořen pluginu zaregistroval v osobním lokálním marketplace. Restartuj desktopovou aplikaci, otevři Plugins Directory, vyber lokální zdroj a nainstaluj Cermat AI Coach. Alternativa: zkopíruj skills/cermat-ai-coach do adresáře skillů podporovaného tvým Codexem. Postup dle https://developers.openai.com/plugins/build/plugins . Lokální instalace sama nezaručuje dostupnost na telefonu.

## Claude
Zabal pouze adresář skills/cermat-ai-coach do ZIP s cermat-ai-coach/SKILL.md na první úrovni. V Customize > Skills nahraj ZIP, pokud je volba dostupná. Pro Claude Code můžeš složku zkopírovat do .claude/skills/ v projektu.

## Veřejný cloudový plugin
Kořen obsahuje přenositelný plugin.json. Pro cloudovou distribuci je nutné vytvořit návrh v oficiálním portálu, nahrát balík, vyplnit metadata, otestovat a projít požadovaným procesem publikace. https://developers.openai.com/plugins/deploy/submission . Pouhé uložení na GitHubu neznamená instalaci na účet. Tento plugin dosud nebyl publikován ani nainstalován.

## Data
Před Start zvol soukromé úložiště mimo repo. Nepoužívej GitHub jako databázi studenta. Ověř čtení a zápis na každém zařízení. Začni zkušebním pokusem a zkontroluj report.
