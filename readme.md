# Gestion des Périphériques de Stockage sous Linux
## Afficher les Périphériques Blocs
```bash
lsblk
```
Affiche des informations sur les disques et partitions.

---

## Création de Partition
### 1️⃣ Disque MBR :
```bash
fdisk /dev/sdb
```
### 2️⃣ Disque GPT :
```bash
gdisk /dev/sdb
```
**Ou avec `parted` (compatible MBR et GPT) :**
```bash
parted /dev/sdb
```

---

## Configuration d'un Système de Fichiers
### 🖥 Windows : 
- **NTFS**
- **FAT32**

### 🐧 Linux : 
- **ext2**
- **ext3**
- **ext4**

#### Formatage en ext4
```bash
mkfs.ext4 /dev/sdb1
```
**Ou :**
```bash
mkfs -t ext4 /dev/sdb1
```

---

## Montage d'une Partition
### Montage Temporaire
```bash
mount /dev/sdb1 /mnt
```
**Ou :**
```bash
mkdir /rep
mount /dev/sdb1 /rep
```

### Montage Permanent
Modifier le fichier `/etc/fstab` :
```bash
vim /etc/fstab
```
Ajouter :
```
/dev/sdb1 /rep ext4 defaults 0 0
```
**Ou avec UUID** :
```bash
blkid /dev/sdb1
```
Puis ajouter dans `/etc/fstab` :
```
UUID=xxxxx-xxxxx /rep ext4 defaults 0 0
```

---

## Suppression d'une Partition
### 1️⃣ Démontage
```bash
umount /dev/sdb1
```
**Ou :**
```bash
umount /rep
```

### 2️⃣ Suppression avec `fdisk`
```bash
fdisk /dev/sdb
```
- **Appuyer sur `d`** pour supprimer une partition.
- **Sélectionner la partition**.
- **Appuyer sur `w`** pour enregistrer.

---

## Création et Configuration d’une Partition SWAP
### 1️⃣ Création de la partition swap
```bash
fdisk /dev/sdb
```
- **Créer une nouvelle partition (`n`)**.
- **Sélectionner le type `82` (Linux swap)**.
- **Enregistrer (`w`)**.

### 2️⃣ Formater en swap
```bash
mkswap /dev/sdb3
```

### 3️⃣ Activer le swap
```bash
swapon /dev/sdb3
```

### 4️⃣ Vérifier l’activation
```bash
lsblk
free -h
```

### 5️⃣ Montage Permanent du Swap
Ajouter dans `/etc/fstab` :
```
/dev/sdb3 none swap sw 0 0
```
**Ou avec UUID** :
```bash
blkid /dev/sdb3
```
Puis ajouter dans `/etc/fstab` :
```
UUID=xxxxx-xxxxx none swap sw 0 0
```

## 🎯 **Résumé des Commandes Principales**
## 🎯 **Résumé des Commandes Principales**
| Action | Commande |
|--------|---------|
| Afficher les périphériques blocs | `lsblk` |
| Création de partition MBR | `fdisk /dev/sdb` |
| Création de partition GPT | `gdisk /dev/sdb` ou `parted /dev/sdb` |
| Formater en ext4 | `mkfs.ext4 /dev/sdb1` |
| Monter temporairement | `mount /dev/sdb1 /mnt` |
| Monter en permanence | Modifier `/etc/fstab` |
| Voir UUID | `blkid /dev/sdb1` |
| Supprimer une partition | `fdisk /dev/sdb` puis `d` |
| Créer une partition swap | `fdisk /dev/sdb` puis `mkswap /dev/sdb3` |
| Activer le swap | `swapon /dev/sdb3` |
