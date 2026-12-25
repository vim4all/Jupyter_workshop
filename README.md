<div align="center">

# 🧰 Використання онлайн-інструментів на базі Python

**Семінар-практикум: Jupyter для викладання електроніки та програмування**

Національний університет «Чернігівська політехніка»

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Jupyter_workshop/HEAD)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Jupyter_workshop)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626040.svg)](https://doi.org/10.5281/zenodo.25626040)
[![Check notebooks](https://github.com/vim4all/Jupyter_workshop/actions/workflows/notebooks.yml/badge.svg)](https://github.com/vim4all/Jupyter_workshop/actions/workflows/notebooks.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![PySpice](https://img.shields.io/badge/PySpice-ngspice-2E7D32)
![build123d](https://img.shields.io/badge/3D-build123d-5C6BC0)
![Мова](https://img.shields.io/badge/мова-українська-FFD500?labelColor=0057B7)

</div>

---

> [!NOTE]
> **🇬🇧 In English: Online Python tools for teaching electronics and programming.** A hands-on workshop in 4 Jupyter notebooks, in Ukrainian, first given in 2024 within the professional development programme "Remote laboratories and distance learning tools in education" at Chernihiv Polytechnic National University (Bohdan Pakhaliuk, PhD).
>
> **Inside:** Jupyter basics and symbolic mathematics with SymPy (including C code generation for a microcontroller), circuit simulation with SchemDraw and PySpice + ngspice (active filters, harmonic distortion, Monte Carlo tolerance analysis), signal processing (FFT, windows, a digital filter exported for CMSIS-DSP, a UART decoder), parametric 3D design of a PCB enclosure in build123d with an interactive viewer and STL/STEP export, a finite-element (scikit-fem) field solution of a microstrip line with its characteristic impedance, 3D antenna patterns in Plotly and measurement analysis with pandas.
>
> Open any notebook in your browser with the **Colab** or **Binder** badge above: nothing to install. The notebooks are free to reuse under [CC BY 4.0](LICENSE).

**Автор:** [Пахалюк Богдан Петрович](https://vim4all.github.io), доктор філософії, кафедра радіотехнічних та вбудованих систем

**Вперше проведено:** 2024 р., у рамках програми підвищення кваліфікації «Дистанційні лабораторії та інструменти дистанційного навчання в освіті»

**Мова:** українська

## ✨ Що всередині

Семінар показує, як за допомогою Jupyter і безкоштовних бібліотек Python побудувати інтерактивні лекції та дистанційні лабораторні роботи з електроніки й програмування — без ліцензій і без встановлення програм у студентів.

- 📝 **Зошит = конспект + лабораторія:** текст, формули LaTeX, код, графіки, звук і 3D-моделі в одному документі
- 🔬 **Інтерактивні приклади:** змінюйте параметри повзунками й одразу бачте результат
- ⚙️ **Моделювання схем** у [PySpice](https://pyspice.fabrice-salvaire.fr/) + [ngspice](https://ngspice.sourceforge.io/), схеми побудовано кодом у [SchemDraw](https://schemdraw.readthedocs.io/) за ДСТУ
- 🔊 **Цифрова обробка сигналів:** спектр, вікна, фільтри — і коефіцієнти, готові для програми мікроконтролера
- 🧲 **Метод скінченних елементів** у [scikit-fem](https://scikit-fem.readthedocs.io/): поле й хвильовий опір мікросмужкової лінії на друкованій платі, підбір ширини доріжки для 50 Ом
- 🧊 **3D-проєктування** корпусу для плати в [build123d](https://build123d.readthedocs.io/) з інтерактивним переглядом і експортом для 3D-друку
- 📊 **Обробка вимірювань** у [pandas](https://pandas.pydata.org/) з апроксимацією фізичної моделі
- ☁️ **Працює в браузері:** [Google Colab](https://colab.research.google.com/github/vim4all/Jupyter_workshop) встановлює все потрібне першою коміркою кожного зошита

## 📚 Теми

| № | Тема | Що розглядається | Відкрити |
|:---:|---|---|:---:|
| 1 | [Jupyter, Python і символьна математика](Тема_01_Jupyter_та_символьна_математика.ipynb) | середовища запуску, Markdown і LaTeX, `%timeit`, віджети, SymPy: рівняння, `dsolve`, ряд Фур'є, генерація C-коду | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Jupyter_workshop/blob/main/Тема_01_Jupyter_та_символьна_математика.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Jupyter_workshop/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_01_Jupyter_%D1%82%D0%B0_%D1%81%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D1%8C%D0%BD%D0%B0_%D0%BC%D0%B0%D1%82%D0%B5%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0.ipynb) |
| 2 | [Моделювання електронних схем: SchemDraw і PySpice](Тема_02_Моделювання_електронних_схем.ipynb) | схеми кодом, перехідний процес RLC-кола, активні ФНЧ і ФВЧ на ОП, спектр і $K_г$, аналіз Монте-Карло | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Jupyter_workshop/blob/main/Тема_02_Моделювання_електронних_схем.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Jupyter_workshop/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_02_%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D1%8E%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F_%D0%B5%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BD%D0%BD%D0%B8%D1%85_%D1%81%D1%85%D0%B5%D0%BC.ipynb) |
| 3 | [Сигнали та цифрова обробка](Тема_03_Сигнали_та_цифрова_обробка.ipynb) | звук у зошиті, FFT і вікна, мікрофон або WAV-файл, фільтр Баттерворта → CMSIS-DSP, часова діаграма і декодер UART | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Jupyter_workshop/blob/main/Тема_03_Сигнали_та_цифрова_обробка.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Jupyter_workshop/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_03_%D0%A1%D0%B8%D0%B3%D0%BD%D0%B0%D0%BB%D0%B8_%D1%82%D0%B0_%D1%86%D0%B8%D1%84%D1%80%D0%BE%D0%B2%D0%B0_%D0%BE%D0%B1%D1%80%D0%BE%D0%B1%D0%BA%D0%B0.ipynb) |
| 4 | [3D-проєктування, моделювання полів і аналіз даних](Тема_04_3D_проєктування_та_візуалізація.ipynb) | параметричний корпус у build123d, STL/STEP, 3D-діаграма спрямованості антени, **метод скінченних елементів**: поле і $Z_0$ мікросмужкової лінії, pandas + `curve_fit`, огляд інших інструментів | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Jupyter_workshop/blob/main/Тема_04_3D_проєктування_та_візуалізація.ipynb) [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Jupyter_workshop/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_04_3D_%D0%BF%D1%80%D0%BE%D1%94%D0%BA%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F_%D1%82%D0%B0_%D0%B2%D1%96%D0%B7%D1%83%D0%B0%D0%BB%D1%96%D0%B7%D0%B0%D1%86%D1%96%D1%8F.ipynb) |

> [!TIP]
> Інтерактивні елементи (повзунки, 3D-моделі, звук) працюють лише у запущеному зошиті: у Colab, Binder або локальному Jupyter. На сторінці GitHub показано збережені результати.

## 🚀 Як запустити

**У браузері (нічого встановлювати не треба)**

- **Google Colab:** кнопка **Open in Colab** у таблиці вище. Виконайте першу комірку — вона встановить ngspice і бібліотеки (близько хвилини), далі *Runtime → Run all*.
- **Binder:** кнопка **launch binder** у таблиці вище (відкриває одразу потрібний зошит) або вгорі сторінки. Середовище збирається з файлів `requirements.txt`, `apt.txt` і `runtime.txt` (перший запуск — кілька хвилин).

**Локально**

```bash
git clone https://github.com/vim4all/Jupyter_workshop.git
cd Jupyter_workshop
python3.12 -m venv .venv && source .venv/bin/activate
pip install jupyterlab -r requirements.txt
sudo apt install ngspice libngspice0-dev libgl1   # Linux (libgl1 потрібна build123d); у Windows: pyspice-post-installation --install-ngspice-dll
jupyter lab
```

Для запису звуку з мікрофона в темі 3 додатково встановіть `pip install sounddevice`.

## 🗂️ Структура репозиторію

```
Тема_01 … Тема_04_*.ipynb   зошити семінару
spice/                      SPICE-моделі (ОП μA741, транзистори, діод)
requirements.txt, apt.txt   залежності для pip і для системи (використовують Binder і CI)
runtime.txt                 версія Python для Binder
tools/check_notebooks.py    перевірка посилань і виконання всіх зошитів
```

Кожна зміна в репозиторії автоматично перевіряється: GitHub Actions виконує всі зошити від початку до кінця і перевіряє посилання ([Check notebooks](https://github.com/vim4all/Jupyter_workshop/actions/workflows/notebooks.yml)).

## 🎓 Курси, побудовані на цих інструментах

- [Основи радіоелектроніки](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian)
- [Схемотехніка радіотехнічних пристроїв](https://github.com/vim4all/Lectures_Schematics_of_radio_technical-devices_in_Ukrainian)
- [Електронні прилади та мікроелектроніка](https://github.com/vim4all/Lectures_Electronic_devices)
- [MicroPython на ESP32](https://github.com/vim4all/Lectures_MicroPython_for_ESP32)

## 📝 Як цитувати

Матеріали заархівовано в [Zenodo](https://doi.org/10.5281/zenodo.25626040) з DOI, тож на них можна посилатися в статтях, методичних матеріалах і робочих програмах. DOI 10.5281/zenodo.25626040 завжди веде на найновішу версію.

> Пахалюк Б. П. Використання онлайн-інструментів на базі Python : матеріали семінару-практикуму. Чернігів : НУ «Чернігівська політехніка», 2026. Zenodo. DOI: [10.5281/zenodo.25626040](https://doi.org/10.5281/zenodo.25626040)

**In English:**

> Pakhaliuk, B. (2026). *Використання онлайн-інструментів на базі Python / Online Python tools for teaching electronics and programming: Jupyter workshop (in Ukrainian)*. Zenodo. [https://doi.org/10.5281/zenodo.25626040](https://doi.org/10.5281/zenodo.25626040)

<details>
<summary>BibTeX</summary>

```bibtex
@misc{pakhaliuk2026workshop,
  author    = {Pakhaliuk, Bohdan},
  title     = {Використання онлайн-інструментів на базі Python / Online Python tools for teaching electronics and programming: Jupyter workshop (in Ukrainian)},
  year      = {2026},
  version   = {2.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25626040},
  url       = {https://doi.org/10.5281/zenodo.25626040}
}
```

</details>

Те саме посилання GitHub показує в меню **Cite this repository** праворуч (файл [`CITATION.cff`](CITATION.cff)).

## 📄 Ліцензія

Матеріали поширюються за ліцензією [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): їх можна вільно використовувати, змінювати й поширювати з посиланням на автора.
