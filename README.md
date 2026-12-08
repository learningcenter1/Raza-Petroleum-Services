# Raza Petroleum ERP

The program holds no business data. All data is kept in one file, `data.json`, in a **private** repository.

## 1. Private data repository
Create a **private** repository named `raza-erp-data` and upload `data.json` to it.

## 2. Access token
GitHub → Settings → Developer settings → Fine-grained tokens. Select only `raza-erp-data`, with **Contents: Read and write**. Copy the token. Never upload it to any repository.

## 3. Website repository
Create a repository (for example `raza-erp`) and upload every file in this folder. Do **not** upload `data.json` here.
Optionally type your GitHub user name in `config.js`. Then Settings → Pages → Deploy from a branch → main → / (root).

## 4. Each device
Open the website. Choose **Use data.json on GitHub**, enter your user name, repository and token, then **Save & Connect**.
On a device that was already using laptop storage: click the storage pill at the top → **Switch to GitHub**.
Export that device's data first if it has entries that are not in `data.json`.

## Notes
* Change the default password after first sign-in (Setup → Users & Password).
* Changes made without internet are held on the device and uploaded when it reconnects.
* Download a backup regularly. Backups contain your data, so never upload them to the website repository.
