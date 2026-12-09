# Commands ran:

**bundled-baseline:**
```
cd ~/research/fyp-secret-detection/fyp/CredData/CredData
source venv/bin/activate
python -m benchmark --scanner gitleaks
```

We ran into an error:
```
INFO[0038] scan time: 38 seconds 248 milliseconds 74 microseconds
WARN[0038] leaks found: 2800
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/__main__.py", line 35, in <module>
    sys.exit(main(sys.argv))
             ~~~~^^^^^^^^^^
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/__main__.py", line 31, in main
    benchmark.run(args.scanner, args.load, args.fix)
    ~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/app.py", line 49, in run
    scanner.run_benchmark(bool(output))
    ~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/scanner/scanner.py", line 237, in run_benchmark
    self.parse_result()
    ~~~~~~~~~~~~~~~~~^^
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/scanner/gitleaks.py", line 39, in parse_result
    _, _, _ = self.check_line_from_meta(line_data["file"], line_data["lineNumber"], line_data["lineNumber"])
              ~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/benchmark/scanner/scanner.py", line 291, in check_line_from_meta
    lost_meta = MetaRow({
        "Id": self.meta_next_id,
    ...<11 lines>...
        "Category": rule
    })
  File "/home/gregolicious/research/fyp-secret-detection/fyp/CredData/CredData/meta_row.py", line 64, in __init__
    raise ValueError(f"ERROR: Category must be set {row}")
ValueError: ERROR: Category must be set {'Id': 11538086, 'FileID': 'f2f66f99', 'Domain': 'GitHub', 'RepoName': 'secret', 'FilePath': 'data060d335b/secret/f2f66f99.json', 'LineStart': 7, 'LineEnd': 7, 'GroundTruth': 'X', 'ValueStart': -1, 'ValueEnd': -1, 'CryptographyKey': '', 'PredefinedPattern': '', 'Category': ''}
```

**Next:** decide between old CredData commit vs own rule-agnostic scorer:

-   I decided to go back and find the commit of when the 2022 result table was published as its the last clear indicator of the bundlded baselines working: 

Cloned the 2022 version of the repository and ran the scorer on the 2022 data. The commands ued was:

**Gitleaks**
```mkdir -p ../../runs
python -m benchmark --scanner gitleaks > ../../runs/2022-gitleaks.txt 2>&1
echo "exit: $?"
```

**TruffleHog**
```
python -m benchmark --scanner trufflehog > ../../runs/2022-trufflehog.txt 2>&1
echo "exit: $?"
```

**shhgit**:
```
python -m benchmark --scanner shhgit > ../../runs/2022-shhgit.txt 2>&1; 
echo "exit: $?"
```
**Wraith**:
```
python -m benchmark --scanner wraith > ../../runs/2022-wraith.txt 2>&1; 
echo "exit: $?"
```

**Credential-digger**:
```
python -m benchmark --scanner credential_digger > ../../runs/2022-credential_digger.txt 2>&1
echo "exit: $?"
```