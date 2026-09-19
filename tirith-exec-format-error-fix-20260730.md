# Fix: tirith `Exec format error` (x86-64 binary on ARM64)

**Date:** 2026-07-30 18:15 UTC  
**Symptôme:** `WARNING [cron_...] tools.tirith_security: tirith spawn failed: [Errno 8] Exec format error: '/home/ai-agent/.hermes/bin/tirith'`  
**Cause:** Le binaire tirith installé était compilé pour x86-64, mais le machine est ARM64 (NVIDIA GPU instance).  
**Statut:** ✅ Résolu — binaire ARM64 v0.3.3 installé.

---

## Diagnostic

```bash
# Architecture du système
$ uname -m
aarch64

# L'ancien binaire était x86-64 (incompatible)
$ file /home/ai-agent/.hermes/bin/tirith
/home/ai-agent/.hermes/bin/tirith: ELF 64-bit LSB pie executable, x86-64, ...
```

## Correction

### Étape 1: Supprimer le binaire x86-64 périmé

```bash
rm /home/ai-agent/.hermes/bin/tirith
rm -f /home/ai-agent/.hermes/.tirith-install-failed
```

### Étape 2: Forcer le re-téléchargement ARM64

```bash
cd /home/ai-agent/.hermes/hermes-agent
python3 -c "
from tools.tirith_security import _install_tirith
installed, reason = _install_tirith(log_failures=True)
print(f'Installed: {installed}, Reason: {reason}')
"
```

Résultat attendu:
```
Installed: /home/ai-agent/.hermes/bin/tirith
Reason: 
```

### Étape 3: Vérifier

```bash
$ file /home/ai-agent/.hermes/bin/tirith
/home/ai-agent/.hermes/bin/tirith: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV)

$ /home/ai-agent/.hermes/bin/tirith check --json --non-interactive --shell posix -- ls -la /tmp 2>&1 | head
{"schema_version":3,"action":"allow","findings":[],"tier_reached":1,...}
```

## Reversal (si nécessaire)

Si le binaire ARM64 pose problème:

```bash
# Supprimer le binaire ARM64
rm /home/ai-agent/.hermes/bin/tirith

# Option A: Laisser tirith se réinstaller automatuellement au prochain run
# (le binaire ARM64 sera re-téléchargé via ensure_installed())

# Option B: Désactiver tirith dans config.yaml
# security:
#   tirith_enabled: false

# Option C: Re-télécharger le binaire x86-64 (si jamais on est sur un x86)
# Ce n'est pas le cas ici — option A recommandée.
```

## État actuel (2026-07-30 18:18)

```
lrwxrwxrwx 1 ai-agent ai-agent       28 juil. 28 16:59 uv -> /home/ai-agent/.local/bin/uv
lrwxrwxrwx 1 ai-agent ai-agent       29 juil. 28 16:59 uvx -> /home/ai-agent/.local/bin/uvx
-rwxrwxr-x 1 ai-agent ai-agent 19767976 juil. 30 18:18 tirith  (ARM aarch64)
```

---

*Généré automatiquement — Hermes Agent*
