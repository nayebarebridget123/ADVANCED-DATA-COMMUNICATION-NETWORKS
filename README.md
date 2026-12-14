# ADVANCED-DATA-COMMUNICATION-NETWORKS
# Reproducible, documented network architecture simulations

Python 3.10+; no external dependencies. Run from this extracted folder:

```bash
python -m unittest discover -s tests -v
python project1_ucu.py
python project2_ucc.py
```

Files: `project1_ucu.py` is the UCU identity-aware firewall and detection model; `project2_ucc.py` is the UCC classification-aware capacity scheduler; `sql/schema.sql` defines four relational tables and integrity constraints; `tests/test_projects.py` verifies authorization, negative paths, fail-closed behavior and SQL constraints. `test_results.txt` records actual local execution.

**Limitations:** All inputs and capacities are fictional. The models do not implement IPsec, 802.1X, WAF, 5G, Wi-Fi radio control, Kubernetes, actual routing or public-cloud infrastructure. A simulation passing does not establish production security or availability.
