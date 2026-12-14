# Deep_learning

Deep Learning lab3 Advarsarial Learning

Data downloaden van Canvas en unzippen in de Deep Learning map... Laat het staan in mapje "advml_data"

Packages are in requirements.txt
Run: pip install -r requirements.txt

**Enable NVIDIA GPU acceleration (Optional):**
On Windows, `pip` installs the CPU-only build of PyTorch by default. If you have an NVIDIA GPU, run the following command after installing the base requirements:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cu128 --force-reinstall
```

Als je nieuwe packages toevoegt graag runnen:
pip freeze > requirements.txt
