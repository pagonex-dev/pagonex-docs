# Guía de Inicio Rápido

## 1. Obtén tus credenciales
Regístrate en [pagonex.net](https://pagonex.net) y accede a tu dashboard.

## 2. Instala el SDK
```bash
pip install pagonex-sdk
```

## 3. Crea tu primera transacción
```python
from pagonex import PagoNexClient

client = PagoNexClient(api_key="tu_api_key")
txn = client.transactions.create(amount=50000, currency="COP", payment_method="pse")
print(f"URL de pago: {txn.payment_url}")
```
