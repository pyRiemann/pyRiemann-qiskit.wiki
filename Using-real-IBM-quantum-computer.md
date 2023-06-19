## Configuration
* the parameter `quantum` available the pipelines provided by pyRiemann-qiskit must be set to `True`
* you need to set the parameter `q_account_token` to either you real API token or to something like "load_account" in the case you have already saved your token with `save_account` method (see blow). `q_account_token` must not be `None` when using a real quantum computer.

## Saving your API token
```
from qiskit_ibm_provider import IBMProvider
IBMProvider.save_account(token=<INSERT_IBM_QUANTUM_TOKEN>)
```