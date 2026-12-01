# Quantum Computing with Qiskit

Classic quantum protocols and algorithms, implemented with **Qiskit** and run on the **Aer** simulator.

| File | What it shows |
|---|---|
| [deutsch_jozsa.py](deutsch_jozsa.py) | **Deutsch–Jozsa algorithm:** decides with a single query whether a function is constant or balanced. A classical computer can need exponentially many queries. |
| [q_teleportation.py](q_teleportation.py) | **Quantum teleportation:** moves a qubit's state using entanglement and two classical bits |
| [superdense_coding.py](superdense_coding.py) | **Superdense coding:** sends two classical bits by transmitting one qubit |
| [CHSH_game.py](CHSH_game.py) | **CHSH game:** players who share entanglement win about 85% of the time, more than the 75% classical limit (Bell inequality) |

## Run it

```bash
pip install -r requirements.txt
python deutsch_jozsa.py
```

## Tech

Python · Qiskit · Qiskit Aer · NumPy

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
