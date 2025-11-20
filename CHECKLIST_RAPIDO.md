# ✅ CHECKLIST RÁPIDO: Exportar/Importar

## 📤 ANTES DE EXPORTAR (OBRIGATÓRIO!)

```bash
# Execute ESTES 2 COMANDOS:
npm run backup:config
git add data/config-backup.json

# Depois commit e push:
git commit -m "Backup"
git push
```

**OU TUDO EM UMA LINHA:**
```bash
npm run backup:config && git add data/config-backup.json && git commit -m "Backup" && git push
```

---

## 📥 DEPOIS DE IMPORTAR

**NADA! É AUTOMÁTICO!** ✨

Apenas inicie:
```bash
npm run dev
```

---

## 🔍 VERIFICAR SE ESTÁ TUDO CERTO

```bash
# Backup existe?
ls data/config-backup.json

# Backup tem usuários?
cat data/config-backup.json | grep -c '"email"'

# Backup está no Git?
git ls-files data/config-backup.json
```

Todos devem funcionar! ✅

---

## 🆘 EMERGÊNCIA: Algo Deu Errado?

```bash
# Restaurar manualmente:
npm run restore:config

# Verificar usuários:
echo "SELECT email FROM users;" | psql $DATABASE_URL
```

---

**REGRA DE OURO:**

> **SEMPRE faça `npm run backup:config && git add data/config-backup.json` ANTES de push!**

---

Leia `WORKFLOW_CORRETO_FINAL.md` para detalhes completos.
