# Lab Auto Register

A Manifest V3 Chrome extension for batch patient registration in lab management portals. It automates creating patient records, selecting contract pricing, applying test packages, and assigning doctors sequentially from a CSV file.

---

## Features

- **CSV & Text Input**: Upload `.csv`/`.txt` files or paste list entries directly into the popup.
- **Sequential Queue Processing**: Registers patients one-by-one and resumes automatically across page redirects.
- **Select2 Interaction**: Handles Select2 search inputs and dropdown selections directly via native DOM events.
- **Customizable Defaults**: Configurable options for Lab Name, Contract (`MRP`, `L To L - A`, `Platinum Card`, etc.), Package Name, and Doctor assignment.
- **Progress Tracking & Error Handling**: Live progress bar showing completed/failed items along with generated patient IDs.

---

## Supported CSV Format

The extension expects patient entries with three fields per line (`Name, Age, Gender`):

```csv
PAREEDA NARSIMHA, 45, Male
HIRAMONI LASKAR, 60, Female
RAVI KUMAR, 35, M
PRIYA S, 15, F
```

*Note: Titles (Mr., Mrs., Ms.) are automatically inferred from the gender and age if not explicitly provided.*

---

## Installation

1. Clone or download this repository.
2. Open Chrome and go to `chrome://extensions/`.
3. Enable **Developer mode** using the toggle in the top right corner.
4. Click **Load unpacked** and select the `lab-auto-register` project folder.

---

## Usage

1. Log into your lab web portal and navigate to the group registration page (`/admin/groups/create`).
2. Click the **Lab Auto Register** extension icon in the toolbar.
3. Configure your batch settings:
   - **Lab Name**
   - **Contract** (e.g., `MRP`, `L To L - A`, `L To L - B`)
   - **Package** (e.g., `Glukem Health Checkup`)
   - **Doctor** (e.g., `Employee Health Checkup`)
4. Upload your `patients.csv` file or paste entries into the text area.
5. Click **▶ Start Registration**.
6. The extension will automatically open the patient creation modal, fill out details, save the record, assign the contract/doctor/package, submit the form, and proceed to the next patient until complete.

---

## Technical Details

- **Manifest Version**: 3
- **Target Host**: `skyblue-boar-647070.hostingersite.com`
- **State Management**: Uses `chrome.storage.local` to store queue state (`reg_status`) and resume execution after page reloads.
- **Select2 Handler**: Simulates native `mousedown`, keypress, and `mouseup` events to interact with Select2 containers dynamically.
