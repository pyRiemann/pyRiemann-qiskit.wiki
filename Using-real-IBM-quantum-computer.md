You need to save your API token to be used by pyRiemann-qiskit. 

```
from qiskit import IBMQ
IBMQ.save_account('MY_API_TOKEN')
```

Usually the pipelines we provide have a parameter `quantum`. 