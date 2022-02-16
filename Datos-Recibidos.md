# Datos recibidos

### ADCREAD

Los datos se reciben con el siguiente formato frente a un POST en /analogInputs/ con form-data ADCREAD y el número de canal. 

POST:

![Untitled](DatosRecibidos/Untitled.png)

Respuesta:

```jsx
{
    "data": [
        {
            "value": -4.000000,
            "unit": "mV",
            "gain": 5,
            "channel": 0,
            "status": "ok"
        },
        {
            "value": -1.000000,
            "unit": "mV",
            "gain": 5,
            "channel": 1,
            "status": "ok"
        }
    ]
}
```

POST:

![Untitled](DatosRecibidos/Untitled%201.png)

Respuesta:

```jsx
{
    "data": [
        {
            "channel": 4,
            "status": "error"
        }
    ]
}
```

---

### ADCRAW

Los datos se reciben con el siguiente formato frente a un POST /analogInputs/ con form-data ADCRAW y el número de canal.

POST:

![Untitled](DatosRecibidos/Untitled%202.png)

Respuesta:

```jsx
{
    "data": [
        {
            "channel": 0,
            "0": 4,
            "1": 0,
            "2": 1,
            "3": 2,
            "4": 0,
            "5": -1,
            "status": "ok"
        }
    ]
}
```

POST:

![Untitled](DatosRecibidos/Untitled%203.png)

Respuesta:

```jsx
{
    "data": [
        {
            "channel": 2,
            "status": "error"
        }
    ]
}{
    "data": [
        {
            "value": -4.000000,
            "unit": "mV",
            "gain": 5,
            "channel": 0,
            "status": "ok"
        },
        {
            "value": -1.000000,
            "unit": "mV",
            "gain": 5,
            "channel": 1,
            "status": "ok"
        }
    ]
}
```