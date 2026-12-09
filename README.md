# coleccion_digital.py


import os, struct

TXT, BIN, FMT = "coleccion.txt", "datos.bin", "iii"
SZ = struct.calcsize(FMT)

for archivo, modo in [(TXT, "x"), (BIN, "xb")]:
    if not os.path.exists(archivo):
        with open(archivo, modo): pass

def agregar():
    try:
        nom = input("Nombre: ").strip()
        cat = input("Categoría: ").strip()
        if not nom or not cat: raise ValueError("Datos vacíos.")
        pop, rar = int(input("Popularidad: ")), int(input("Rareza: "))
        if not (1 <= pop <= 100 and 1 <= rar <= 100):
            raise ValueError("Valores de 1 a 100.")
        with open(TXT, "r", encoding="utf-8") as f:
            uid = sum(1 for l in f if l.strip()) + 1
        with open(TXT, "a", encoding="utf-8") as f:
            f.write(f"{uid}|{nom}|{cat}\n")
        with open(BIN, "ab") as f:
            f.write(struct.pack(FMT, uid, pop, rar))
        print("Guardado.")
    except (ValueError, OSError) as e: print("Error:", e)
    finally: print("Fin del registro.")

def mostrar():
    try:
        with open(TXT, encoding="utf-8") as f:
            print(f.read() or "Colección vacía.")
    except OSError as e: print("Error:", e)

def buscar():
    try:
        q = input("Nombre a buscar: ").strip().lower()
        if not q: raise ValueError("Búsqueda vacía.")
        with open(TXT, encoding="utf-8") as f:
            resultados = [l.strip() for l in f if q in l.split("|")[1].lower()]
        print("\n".join(resultados) if resultados else "No encontrado.")
    except (ValueError, OSError, IndexError) as e: print("Error:", e)

def mostrar_bin():
    try:
        with open(BIN, "rb") as f:
            while b := f.read(SZ):
                if len(b) != SZ: raise struct.error("Registro incompleto.")
                uid, pop, rar = struct.unpack(FMT, b)
                print(f"ID {uid}: Popularidad {pop}, Rareza {rar}")
    except (OSError, struct.error) as e: print("Error:", e)
    finally: print("Fin binario.")

while True:
    print("\n===== MI COLECCIÓN DIGITAL =====")
    print("1. Agregar\n2. Mostrar colección\n3. Buscar")
    print("4. Datos binarios\n5. Salir")
    op = input("Opción: ")
    if op == "1": agregar()
    elif op == "2": mostrar()
    elif op == "3": buscar()
    elif op == "4": mostrar_bin()
    elif op == "5": break
    else: print("Opción inválida.")
