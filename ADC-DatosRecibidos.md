# Datos recibidos

### ADCREAD

Los datos se reciben con el siguiente formato frente a un POST en /analogInputs/ con form-data ADCREAD y el número de canal. 

POST:

![Untitled](https://user-images.githubusercontent.com/28155846/154346405-e983ba59-dd4d-477e-8e27-479d078292c3.png)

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

![Untitled 1](https://user-images.githubusercontent.com/28155846/154346417-5706da48-8d84-4cb5-98e2-94c51eb00948.png)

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

![Untitled 2](https://user-images.githubusercontent.com/28155846/154346436-e10ef157-a9d9-45d3-8580-1cf44cc84a01.png)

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

![Untitled 3](https://user-images.githubusercontent.com/28155846/154346444-c20eb22e-1b48-4adb-aaf3-7e84d9bb9fc8.png)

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