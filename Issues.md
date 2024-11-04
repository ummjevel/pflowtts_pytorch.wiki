# Install

### when calculate normalization statistics

matcha-tts is using -e install mode and setup.py but pflowtts_pytorch is setup.py for only monotonic alignment installation. 

so if you use matcha-tts's setup.py and pyproject.toml, you can use data/filelists/ljspeech*.txt(tacotron one) file without modification.

if you want to use just same file with tacotron one, execute like this in pflowtts_pytorch folder:

```
python pflow/utils/generate_data_statistics.py -i ljspeech.yaml
```