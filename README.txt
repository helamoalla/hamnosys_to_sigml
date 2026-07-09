Copyright (c) <2019> <carolina neves>
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "HamNoSys2SiGML"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, and/or sell copies of the merged or modified Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.



HamNoSys2SiGML is an automation system designed to receive a set of HamNoSys codes with the optional addition of its respective glosses, in said order, and return its SiGML.

Requirements:
*python 3.7.3


Our tool receives HamNoSys symbols. Optionally, the user can also provide their respective glosses. If so, the number of glosses must be equal to the number of HamNoSys symbols. The input must be identified by their quotes.

To run:
   python HamNoSys2SiGML.py "hamnosysSymbols" ("glosses")

   Ex:. python HamNoSyS2SiGML.py "hamnosyssymbol_GOOD hamnosyssymbol_MORNING" ("GOOD MORNING")
   *in brackets are the input which optionally. the brackets should not be included in the input	

The user also can extend the notation by adding the created HamNoSys codes and respective SiGMLs in the conversionSpreadSheet.txt.


parser.py: The parser developed is prepared to read an HTML exported from ELAN with two tiers (Glosses and HamNoSys respectively). If the user wishes to read a different input, for example a different number of tiers, this parser requires the appropriate adjustments.

RunPythonScripts.cs: The python scripts to be saved in a folder "PythonScripts" within the Unity Assets folder. The output from the the parser.py will also be saved in this same folder. The sigml output will be also be saved within the Unity Assets folder, but in the folder "SiGML_Files". 


For a more detailed description: https://www.aclweb.org/anthology/2020.lrec-1.739/


# HamNoSys2SiGML

A Python tool for converting **HamNoSys** notation into **SiGML** and automatically generating SiGML files from the **Dicta-Sign** online dictionary.

## Features

* Convert HamNoSys strings into valid SiGML files.
* Automatically scrape the Dicta-Sign dictionary.
* Generate one SiGML file for each available sign.
* Support for multiple sign languages available in Dicta-Sign:

  * 🇫🇷 LSF (French Sign Language)
  * 🇩🇪 DGS (German Sign Language)
  * 🇬🇧 BSL (British Sign Language)
  * 🇬🇷 GSL (Greek Sign Language, when available)

---

# Project Structure

```text
HamNoSys2SiGML/
│
├── HamNoSys2SiGML.py
├── scrape_dictasign_to_sigml.py
├── Original/
│   └── conversionSpreadSheet.txt
├── sigml_output/
└── README.md
```

---

# Requirements

* Python 3.9 or newer
* Internet connection (required only for scraping)

Install the required dependencies:

```bash
pip install requests beautifulsoup4
```

---

# Usage

## 1. Convert a HamNoSys string into a SiGML file

Run the original converter:

```bash
python HamNoSys2SiGML.py "<hamnosys_string>" "<gloss>" > output.sigml
```

### Example

```bash
python HamNoSys2SiGML.py "" "accueillir" > accueillir.sigml
```

This command generates:

```text
accueillir.sigml
```

---

## 2. Generate SiGML files from the Dicta-Sign dictionary

The scraper performs the following steps automatically:

1. Retrieves concepts from the Dicta-Sign dictionary.
2. Opens the details page of each concept.
3. Extracts the available HamNoSys notation.
4. Converts the HamNoSys notation into SiGML.
5. Saves the generated `.sigml` files.

---

## Test the scraper

To test the scraper with only **10 concepts**:

### French

```bash
python scrape_dictasign_to_sigml.py french 10
```

### German

```bash
python scrape_dictasign_to_sigml.py german 10
```

### English

```bash
python scrape_dictasign_to_sigml.py english 10
```

The second argument limits the number of concepts processed and is useful for testing.

---

## Generate the complete dictionary

### French

```bash
python scrape_dictasign_to_sigml.py french
```

### German

```bash
python scrape_dictasign_to_sigml.py german
```

### English

```bash
python scrape_dictasign_to_sigml.py english
```

---

# Output

The generated files are stored in:

```text
sigml_output/
```

Example:

```text
sigml_output/
│
├── french/
│   ├── BSL/
│   ├── DGS/
│   ├── GSL/
│   └── LSF/
│
├── german/
│   ├── BSL/
│   ├── DGS/
│   ├── GSL/
│   └── LSF/
│
└── english/
    ├── BSL/
    ├── DGS/
    ├── GSL/
    └── LSF/
```

Each generated file is a standard `.sigml` file that can be used with compatible sign-language avatar systems.

---

# Notes

* Keep `conversionSpreadSheet.txt` inside the `Original/` directory.
* Run the scripts from the project root directory.
* An Internet connection is required when using the scraper.
* The number of generated SiGML files depends on the sign language entries available for each concept in the Dicta-Sign dictionary.

---

# Example Workflow

```bash
# Install dependencies
pip install requests beautifulsoup4

# Test with 10 French concepts
python scrape_dictasign_to_sigml.py french 10

# Generate the full French dictionary
python scrape_dictasign_to_sigml.py french

# Generate the full German dictionary
python scrape_dictasign_to_sigml.py german

# Generate the full English dictionary
python scrape_dictasign_to_sigml.py english
```

---

# Credits

This project is based on the original **HamNoSys2SiGML** converter developed by **Carolina Neves**.

The project has been extended with an automated scraping pipeline that retrieves HamNoSys notation from the **Dicta-Sign** online dictionary and generates SiGML files in bulk.
