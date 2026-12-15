# WADF202 — Lab 3: Data Carving with XXD, Binwalk and Scalpel

## Evidence Preparation & Baseline Integrity Verification

* **Working Directory:** `~/WADF202_Lab3/evidence`
* **Evidence Preservation:** Collected all three authorized lab evidence files (`120M.7z`, `Ch01InChap01.dd`, and `J_ub_law.jpg`) into the dedicated working directory and recorded baseline MD5 and SHA-256 cryptographic hashes prior to analysis to ensure forensic integrity.

| Evidence File | Size | MD5 Hash | SHA-256 Hash |
| :--- | :--- | :--- | :--- |
| `120M.7z` | 36 MB (`36,720,470` bytes) | `dfe7b5424e54cd1bf50d5df47aceeb3c` | `2d2a3d93c9ec65bcad9f89c9894429ea72caa8add07726a3b96ec9a6ab6a58ce` |
| `Ch01InChap01.dd` | 1.5 MB | `a117773bcf1fc88ec0ab8e0a349fbbcb` | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| `J_ub_law.jpg` | 1.7 MB (`1,692,150` bytes) | `83a360ac7f7e0ca318e5bfe39f95f137` | `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` |

![Evidence Setup and Baseline Hashes](https://github.com/user-attachments/assets/9a5aaff2-2b38-4470-bd1d-7ced67dfff79)



## Part A — File Signatures and Hex Analysis

* **Objective:** Inspect `J_ub_law.jpg` using `xxd` to identify JPEG header and footer file signatures, convert the binary file into a plain hexadecimal dump, reconstruct the image via reverse-hexdump (`xxd -r -p`), and verify bit-for-bit integrity using MD5 and SHA-256 hashes.
* **Commands Executed:**
  ```bash
  mkdir -p ~/WADF202_Lab3/part_a && cd ~/WADF202_Lab3/part_a
  xxd ../evidence/J_ub_law.jpg | head -n 5
  xxd ../evidence/J_ub_law.jpg | tail -n 5
  xxd -p ../evidence/J_ub_law.jpg > J_ub_law_plain.hex
  xxd -r -p J_ub_law_plain.hex J_ub_law_reconstructed.jpg
  md5sum ../evidence/J_ub_law.jpg J_ub_law_reconstructed.jpg
  sha256sum ../evidence/J_ub_law.jpg J_ub_law_reconstructed.jpg


  ## Part B — Examine Embedded Metadata-Like Content

* **Objective:** Use `xxd` and `strings` to inspect `J_ub_law.jpg` for embedded EXIF and XMP metadata strings (camera details, editing software, names, timestamps, and other descriptive tags), recording only verified findings and explicitly marking absent fields as `"not found"`.
* **Commands Executed:**
  ```bash
  mkdir -p ~/WADF202_Lab3/part_b && cd ~/WADF202_Lab3/part_b
  xxd ../evidence/J_ub_law.jpg | head -n 60
  strings -n 4 ../evidence/J_ub_law.jpg | head -n 35
  strings -n 4 ../evidence/J_ub_law.jpg | grep -iE "gps|lat|lon|copyright|nikon|howard"


 ![Part B Strings Metadata Output](https://github.com/user-attachments/assets/3ed49718-19bc-480c-97e6-9fd48c9aafad)

![Part B XXD Hex Header Output](https://github.com/user-attachments/assets/fad7848d-32da-4eea-9586-c4f99f487c3b)

![Part B XMP History Output](https://github.com/user-attachments/assets/9a243de1-7e68-4214-b2ee-75cf4fef63b8)


## Part C — Direct Data-Unit Examination with The Sleuth Kit

* **Objective:** Examine `Ch01InChap01.dd` across the image, volume, filesystem, metadata (inode), and raw data-unit (sector/block) layers using The Sleuth Kit (`img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, and `blkcat`) to locate and recover deleted files directly from unallocated sectors.
* **Commands Executed:**
  ```bash
  mkdir -p ~/WADF202_Lab3/part_c && cd ~/WADF202_Lab3/part_c
  img_stat ../evidence/Ch01InChap01.dd
  mmls ../evidence/Ch01InChap01.dd
  fsstat ../evidence/Ch01InChap01.dd
  fls -r -p ../evidence/Ch01InChap01.dd
  istat ../evidence/Ch01InChap01.dd 11
  istat ../evidence/Ch01InChap01.dd 15
  icat ../evidence/Ch01InChap01.dd 11 > recovered_confirmation.txt
  icat ../evidence/Ch01InChap01.dd 15 > recovered_letter1.txt
  blkcat ../evidence/Ch01InChap01.dd 284
  blkcat ../evidence/Ch01InChap01.dd 312


 ![](https://github.com/user-attachments/assets/960ea0ed-22db-46d1-b595-835d01954fd9)



 ## Part D — Embedded File Discovery with Binwalk

* **Objective:** Scan available lab evidence with `binwalk` to identify embedded file structures and magic-byte signatures, document the availability of `File_carving.docx`, and demonstrate signature analysis and offset-based extraction.
* **Evidence Availability Limitation:**
  * Checked `~/WADF202_Lab3/evidence/File_carving.docx`; the file was not provided in the lab evidence set (`No such file or directory`). Per lab instructions, this limitation was documented and `binwalk` analysis was executed against the supplied evidence files (`J_ub_law.jpg` and `Ch01InChap01.dd`).
* **Commands Executed:**
  ```bash
  mkdir -p ~/WADF202_Lab3/part_d && cd ~/WADF202_Lab3/part_d
  ls -la ~/WADF202_Lab3/evidence/File_carving.docx
  binwalk ../evidence/J_ub_law.jpg
  binwalk ../evidence/Ch01InChap01.dd
  binwalk -e ../evidence/J_ub_law.jpg -C ./extracted_jpg
  dd if=../evidence/J_ub_law.jpg of=carved_exif_tiff.bin bs=1 skip=12 count=26832


![](https://github.com/user-attachments/assets/a7a79d7f-ee90-42d2-8b7d-66c14c11da0d)



## Part E — Prepare the USB Image

* **Objective:** Extract `120M.7z`, identify the extracted USB forensic image and acquisition log, verify cryptographic hashes against the original acquisition record, and inspect the image with The Sleuth Kit (`img_stat`, `mmls`, `fsstat`, and `fls`) to independently confirm the partition table structure, starting sector offset, and filesystem contents.
* **Commands Executed:**
  ```bash
  mkdir -p ~/WADF202_Lab3/part_e && cd ~/WADF202_Lab3/part_e
  7z x ../evidence/120M.7z
  cd ~/WADF202_Lab3/part_e/120M
  ls -lh
  md5sum *
  sha1sum usb_fat_carving.001
  sha256sum *
  cat usb_fat_carving.001.txt
  img_stat usb_fat_carving.001
  mmls usb_fat_carving.001
  fsstat -o 128 usb_fat_carving.001 | head -n 30
  fls -r -p -o 128 usb_fat_carving.001






![](https://github.com/user-attachments/assets/86956014-71cc-4202-a782-05c881eee415)

<img width="792" height="787" alt="image" src="https://github.com/user-attachments/assets/ef7f5070-99bb-4de4-8027-ec28ab0cae6a" />

<img width="1000" height="727" alt="image" src="https://github.com/user-attachments/assets/f3d54c98-7fea-4b8e-9fff-728526070866" />


* **Visual Verification & Hash Record of Recovered JPEG Images:**

| Carved Artifact | Folder | Dimensions / Size | MD5 Hash | SHA-256 Hash | Visual Content Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `00000000.jpg` | `jpg-2-0/` | `1920 × 1080` (`3.0 MB`) | `280d788eb3d1d48b93e88374440b1cc9` | `df36e6bcb12c782ab67a6662b5d8d306383cfe67ca050485a0f97d2db1aff293` | University of Baltimore ("B 1925 UNIVERSITY OF BALTIMORE") promotional banner with red/blue duotone statue portrait |
| `00000008.jpg` | `jpg-3-0/` | JFIF JPEG | `6ea7a6c2e3988a8147e58caee15dc9d6` | `3eeeb18dbaaf50a6ae3cbb7630bd7fe426b317eb79fc951f3a6ceb601f8639d1` | Close-up photograph of an orange-and-white tabby kitten on its back with paw raised (`i-love-cats-cute-cats.jpg`) |
```[cite: 18, 19, 20, 21]

### Screenshots to Drop at the Bottom of Part F
Drag and drop these **5 screenshots** right underneath your **Part F** section in GitHub `README.md` (in this order):
1. `image_816e29.png` — `grep` active rules in `scalpel.conf` and `scalpel` carving execution (`291` files carved)[cite: 17]
2. `image_8179ea.jpg` — `audit.txt` output (`Chop: NO`) and MD5 hashes for `00000000.jpg` and `00000008.jpg`[cite: 21]
3. `image_817262.jpg` — `sha256sum` of all 17 carved JPEGs and post-carving MD5 verification of `usb_fat_carving.001` (`ba4a1d0ba49f4a6667b00a3b3e85e604`)[cite: 18]
4. `image_8175ea.jpg` — Visual verification of recovered `00000000.jpg` (University of Baltimore banner)[cite: 19]
5. `image_817910.jpg` — Visual verification of recovered `00000008.jpg` (tabby kitten photograph)[cite: 20]








 
