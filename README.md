# Komorebi — Atajos de teclado

## Sistema
| Atajo | Acción |
|-------|--------|
| `Alt + O` | Recargar whkd |
| `Alt + Shift + O` | Recargar configuración de komorebi |
| `Alt + I` | Toggle atajos (activar/desactivar) |
| `Alt + Q` | Re-tile (reorganizar ventanas) |
| `Alt + P` | Pausar / reanudar komorebi |

## Ventanas
| Atajo | Acción |
|-------|--------|
| `Alt + Shift + Q` | Cerrar ventana |
| `Alt + Shift + M` | Minimizar ventana |
| `Alt + F` | Toggle flotante |
| `Alt + Shift + F` | Toggle monocle (pantalla completa) |
| `Alt + Shift + Enter` | Promover ventana al master |

## Foco
| Atajo | Acción |
|-------|--------|
| `Alt + ←` | Enfocar izquierda |
| `Alt + →` | Enfocar derecha |
| `Alt + ↑` | Enfocar arriba |
| `Alt + ↓` | Enfocar abajo |
| `Alt + Shift + [` | Foco anterior (ciclo) |
| `Alt + Shift + ]` | Foco siguiente (ciclo) |

## Mover ventanas
| Atajo | Acción |
|-------|--------|
| `Alt + Shift + ←` | Mover izquierda |
| `Alt + Shift + →` | Mover derecha |
| `Alt + Shift + ↑` | Mover arriba |
| `Alt + Shift + ↓` | Mover abajo |

## Redimensionar
| Atajo | Acción |
|-------|--------|
| `Alt + +` | Aumentar ancho |
| `Alt + -` | Reducir ancho |
| `Alt + Shift + +` | Aumentar alto |
| `Alt + Shift + -` | Reducir alto |

## Layout
| Atajo | Acción |
|-------|--------|
| `Alt + X` | Voltear horizontal |
| `Alt + Y` | Voltear vertical |

## Workspaces — ir a
| Atajo | Acción |
|-------|--------|
| `Alt + 1` | Workspace 1 |
| `Alt + 2` | Workspace 2 |
| `Alt + 3` | Workspace 3 |
| `Alt + 4` | Workspace 4 |
| `Alt + 5` | Workspace 5 |
| `Alt + 6` | Workspace 6 |
| `Alt + 7` | Workspace 7 |
| `Alt + 8` | Workspace 8 |

## Workspaces — mover ventana
| Atajo | Acción |
|-------|--------|
| `Alt + Shift + 1` | Mover al workspace 1 |
| `Alt + Shift + 2` | Mover al workspace 2 |
| `Alt + Shift + 3` | Mover al workspace 3 |
| `Alt + Shift + 4` | Mover al workspace 4 |
| `Alt + Shift + 5` | Mover al workspace 5 |
| `Alt + Shift + 6` | Mover al workspace 6 |
| `Alt + Shift + 7` | Mover al workspace 7 |
| `Alt + Shift + 8` | Mover al workspace 8 |

---

## Comandos de terminal

```powershell
komorebic start --whkd       # Iniciar komorebi + whkd
komorebic stop               # Detener komorebi
komorebic reload             # Recargar configuración
komorebic retile             # Reorganizar ventanas

komorebic enable-autostart --whkd   # Activar autostart al encender PC
komorebic disable-autostart         # Desactivar autostart
```
