## Diagrama de paquetes

@startuml Blackjack_Definitivo

title DIAGRAMA UML DEFINITIVO - BLACKJACK

' =====================================================
' CONFIGURACIÓN VISUAL
' =====================================================

skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam linetype ortho
skinparam packageStyle rectangle
skinparam classAttributeIconSize 0
skinparam roundcorner 8

skinparam package {
    BackgroundColor #B4D9F5
    BorderColor #2169FF
    FontColor #000000
    FontStyle bold
}

skinparam class {
    BackgroundColor #FFF2CC
    BorderColor #C9A227
    FontColor #000000
    ArrowColor #333333
}

skinparam interface {
    BackgroundColor #FFF2CC
    BorderColor #C9A227
}

skinparam enum {
    BackgroundColor #FFF2CC
    BorderColor #C9A227
}

hide empty members

' =====================================================
' 1. MODEL
' 8 CLASES + 5 ENUMS = 13 ELEMENTOS
' =====================================================

package "model" as pModel {

    class Usuario {
        - id: int
        - nombreUsuario: String
        - correo: String
        - claveHash: String
        - saldo: double
        - fechaRegistro: LocalDateTime
        --
        + depositarPuntos(cantidad: double): void
        + descontarPuntos(cantidad: double): boolean
        + recuperarPuntos(): void
        + tieneSaldo(cantidad: double): boolean
    }

    class Partida {
        - id: int
        - fechaInicio: LocalDateTime
        - fechaFin: LocalDateTime
        - mazo: Mazo
        - manoCrupier: Mano
        - manosJugador: List<ManoJugador>
        - estadoActual: Estado
        - finalizada: boolean
        --
        + iniciar(): void
        + pedirCarta(indiceMano: int): void
        + plantarse(indiceMano: int): void
        + doblarApuesta(indiceMano: int): boolean
        + dividirMano(): boolean
        + ejecutarTurnoCrupier(): void
        + finalizar(): void
        + estaFinalizada(): boolean
    }

    class Carta {
        - palo: Palo
        - valor: ValorCarta
        - valorNumerico: int
        --
        + obtenerValor(): int
        + esAs(): boolean
        + esFigura(): boolean
    }

    class Mazo {
        - cartas: List<Carta>
        --
        + barajar(): void
        + repartirCarta(): Carta
        + estaVacio(): boolean
        + agregarCarta(carta: Carta): void
        + cantidadCartas(): int
    }

    class Mano {
        # cartas: List<Carta>
        --
        + agregarCarta(carta: Carta): void
        + calcularPuntuacion(): int
        + tieneBlackjackNatural(): boolean
        + superaVeintiuno(): boolean
        + obtenerCantidadCartas(): int
        + obtenerCartas(): List<Carta>
    }

    class ManoJugador {
        - apuesta: Apuesta
        - resultado: Resultado
        - plantada: boolean
        - doblada: boolean
        - dividida: boolean
        - asDividido: boolean
        --
        + plantarse(): void
        + doblar(): void
        + puedePedirCarta(): boolean
        + puedeDoblar(): boolean
        + puedeDividir(): boolean
        + finalizarMano(): void
    }

    class Apuesta {
        - montoInicial: double
        - montoTotal: double
        - montoAdicional: double
        - liquidada: boolean
        --
        + aumentarApuesta(cantidad: double): boolean
        + obtenerRetorno(resultado: Resultado): double
        + liquidar(): void
        + estaLiquidada(): boolean
    }

    class HistorialPartida {
        - id: int
        - fecha: LocalDateTime
        - resultado: Resultado
        - apuestaTotal: double
        - puntosGanados: double
        - puntosPerdidos: double
        - saldoFinal: double
        --
        + registrarResultado(resultado: Resultado): void
        + calcularBalance(): double
    }

    enum Palo {
        CORAZONES
        DIAMANTES
        TREBOLES
        PICAS
    }

    enum ValorCarta {
        AS
        DOS
        TRES
        CUATRO
        CINCO
        SEIS
        SIETE
        OCHO
        NUEVE
        DIEZ
        JOTA
        REINA
        REY
    }

    enum Resultado {
        GANADA
        PERDIDA
        EMPATE
        BLACKJACK
    }

    enum EstadoPartida {
        INICIAL
        TURNO_JUGADOR
        TURNO_CRUPIER
        FINALIZADA
    }

    enum TipoMovimiento {
        APUESTA
        GANANCIA
        PERDIDA
        DEVOLUCION
        RECUPERACION
    }
}

' =====================================================
' 2. DTO
' =====================================================

package "dto" as pDTO {

    class UsuarioDTO {
        + id: int
        + nombreUsuario: String
        + correo: String
        + saldo: double
    }

    class PartidaDTO {
        + id: int
        + puntuacionJugador: int
        + puntuacionCrupier: int
        + estado: EstadoPartida
        + resultado: Resultado
        + cartasJugador: List<CartaDTO>
        + cartasCrupier: List<CartaDTO>
        + manosJugador: List<List<CartaDTO>>
        + saldoActual: double
        + apuestaTotal: double
    }

    class CartaDTO {
        + palo: String
        + valor: String
        + imagen: String
        + visible: boolean
    }

    class ApuestaDTO {
        + montoInicial: double
        + montoTotal: double
        + montoAdicional: double
        + saldoDisponible: double
    }

    class HistorialDTO {
        + id: int
        + fecha: LocalDateTime
        + resultado: String
        + apuesta: double
        + puntosGanados: double
        + puntosPerdidos: double
        + saldoFinal: double
    }
}

' =====================================================
' 3. FACTORY
' =====================================================

package "factory" as pFactory {

    abstract class CartaFactory {
        {abstract} + crearCarta(palo: Palo, valor: ValorCarta): Carta
    }

    class CartaFactoryEstandar {
        + crearCarta(palo: Palo, valor: ValorCarta): Carta
    }

    class MazoFactory {
        - cartaFactory: CartaFactory
        --
        + crearMazo(): Mazo
    }
}

' =====================================================
' 4. STATE
' =====================================================

package "state" as pState {

    interface Estado {
        + iniciar(partida: Partida): void
        + pedirCarta(partida: Partida, indiceMano: int): void
        + plantarse(partida: Partida, indiceMano: int): void
        + ejecutarTurno(partida: Partida): void
    }

    class EstadoInicial {
        + iniciar(partida: Partida): void
        + pedirCarta(partida: Partida, indiceMano: int): void
        + plantarse(partida: Partida, indiceMano: int): void
        + ejecutarTurno(partida: Partida): void
    }

    class EstadoTurnoJugador {
        + iniciar(partida: Partida): void
        + pedirCarta(partida: Partida, indiceMano: int): void
        + plantarse(partida: Partida, indiceMano: int): void
        + ejecutarTurno(partida: Partida): void
    }

    class EstadoTurnoCrupier {
        + iniciar(partida: Partida): void
        + pedirCarta(partida: Partida, indiceMano: int): void
        + plantarse(partida: Partida, indiceMano: int): void
        + ejecutarTurno(partida: Partida): void
    }

    class EstadoFinalizado {
        + iniciar(partida: Partida): void
        + pedirCarta(partida: Partida, indiceMano: int): void
        + plantarse(partida: Partida, indiceMano: int): void
        + ejecutarTurno(partida: Partida): void
    }
}

' =====================================================
' 5. STRATEGY
' =====================================================

package "strategy" as pStrategy {

    interface EstrategiaCrupier {
        + debePedirCarta(mano: Mano): boolean
    }

    class EstrategiaClasica {
        + debePedirCarta(mano: Mano): boolean
    }
}

' =====================================================
' 6. SERVICE
' =====================================================

package "service" as pService {

    class JuegoService {
        - observadores: List<Observador>
        - estrategiaCrupier: EstrategiaCrupier
        - mazoFactory: MazoFactory
        --
        + iniciarPartida(usuario: Usuario, apuesta: double): PartidaDTO
        + pedirCarta(indiceMano: int): PartidaDTO
        + plantarse(indiceMano: int): PartidaDTO
        + doblarApuesta(indiceMano: int): PartidaDTO
        + dividirMano(): PartidaDTO
        + ejecutarTurnoCrupier(): PartidaDTO
        + finalizarPartida(): PartidaDTO
        + agregarObservador(observador: Observador): void
        + eliminarObservador(observador: Observador): void
        + notificarObservadores(): void
    }

    class UsuarioService {
        - usuarioDAO: UsuarioDAO
        --
        + registrarUsuario(usuario: Usuario): UsuarioDTO
        + iniciarSesion(correo: String, clave: String): UsuarioDTO
        + consultarSaldo(idUsuario: int): double
        + actualizarSaldo(usuario: Usuario): void
    }

    class ApuestaService {
        - usuarioDAO: UsuarioDAO
        - partidaDAO: PartidaDAO
        - movimientoDAO: MovimientoPuntosDAO
        - conexionBD: ConexionBD
        --
        + validarApuesta(saldo: double, monto: double): boolean
        + registrarApuesta(apuesta: Apuesta): void
        + procesarDobleApuesta(apuesta: Apuesta): boolean
        + procesarSplit(apuesta: Apuesta): boolean
        + liquidarPartida(partida: Partida, usuario: Usuario): void
        + calcularRetorno(apuesta: Apuesta, resultado: Resultado): double
        + aplicarRecuperacion(usuario: Usuario): void
    }

    class HistorialService {
        - partidaDAO: PartidaDAO
        --
        + registrarPartida(partida: HistorialPartida): void
        + consultarHistorial(idUsuario: int): List<HistorialDTO>
    }

    class PuntuacionService {
        --
        + calcularPuntuacion(mano: Mano): int
        + tieneBlackjack(mano: Mano): boolean
        + determinarResultado(jugador: ManoJugador, crupier: Mano): Resultado
        + compararPuntuaciones(jugador: Mano, crupier: Mano): Resultado
    }

    interface Observador {
        + actualizar(partida: PartidaDTO): void
    }

    interface Sujeto {
        + agregarObservador(observador: Observador): void
        + eliminarObservador(observador: Observador): void
        + notificarObservadores(): void
    }
}

' =====================================================
' 7. DAO
' =====================================================

package "dao" as pDAO {

    class UsuarioDAO {
        - conexionBD: ConexionBD
        --
        + guardar(usuario: Usuario, conexion: Connection): void
        + buscarPorCorreo(correo: String): Usuario
        + buscarPorId(id: int): Usuario
        + actualizarSaldo(usuario: Usuario, conexion: Connection): void
    }

    class PartidaDAO {
        - conexionBD: ConexionBD
        --
        + guardar(partida: HistorialPartida, idUsuario: int, conexion: Connection): void
        + consultarHistorial(idUsuario: int): List<HistorialDTO>
        + consultarPorId(id: int): HistorialPartida
    }

    class MovimientoPuntosDAO {
        - conexionBD: ConexionBD
        --
        + registrarMovimiento(idUsuario: int, tipo: TipoMovimiento, cantidad: double, conexion: Connection): void
        + consultarMovimientos(idUsuario: int): List<MovimientoPuntos>
    }
}

' =====================================================
' 8. DATABASE
' =====================================================

package "database" as pDatabase {

    class ConexionBD {
        - URL: String
        - usuario: String
        - clave: String
        --
        + obtenerConexion(): Connection
        + cerrarConexion(conexion: Connection): void
    }
}

' =====================================================
' 9. CONTROLLER
' =====================================================

package "controller" as pController {

    class JuegoController {
        - juegoService: JuegoService
        --
        + iniciarPartida(apuesta: double): void
        + pedirCarta(indiceMano: int): void
        + plantarse(indiceMano: int): void
        + doblarApuesta(indiceMano: int): void
        + dividirMano(): void
    }

    class UsuarioController {
        - usuarioService: UsuarioService
        --
        + registrar(nombre: String, correo: String, clave: String): void
        + iniciarSesion(correo: String, clave: String): void
        + cerrarSesion(): void
    }

    class ApuestaController {
        - apuestaService: ApuestaService
        --
        + seleccionarApuesta(monto: double): void
        + apostarTodo(): void
        + validarSaldo(monto: double): boolean
    }

    class HistorialController {
        - historialService: HistorialService
        --
        + cargarHistorial(idUsuario: int): List<HistorialDTO>
    }
}

' =====================================================
' 10. UTIL
' =====================================================

package "util" as pUtil {

    class Validador {
        + validarCorreo(correo: String): boolean
        + validarClave(clave: String): boolean
        + validarMonto(monto: double): boolean
        + validarNombreUsuario(nombre: String): boolean
    }

    class Constantes {
        {static} + SALDO_INICIAL: double = 2000
        {static} + PUNTOS_RECUPERACION: double = 500
        {static} + APUESTAS_PERMITIDAS: double[]
        {static} + PUNTUACION_MAXIMA: int = 21
        {static} + PUNTUACION_CRUPIER: int = 17
        {static} + PAGO_BLACKJACK: double = 2.5
        {static} + PAGO_NORMAL: double = 2.0
    }
}

' =====================================================
' 11. VIEW
' =====================================================

package "view" as pView {

    class VentanaPrincipal {
        - panelActual: JPanel
        --
        + mostrarPanel(panel: JPanel): void
        + iniciarAplicacion(): void
        + mostrarMensaje(mensaje: String): void
    }

    class PanelMenu {
        --
        + mostrarMenu(): void
        + abrirJuego(): void
        + abrirHistorial(): void
        + abrirReglas(): void
    }

    class PanelMesa {
        - panelJugador: PanelJugador
        - panelCrupier: PanelCrupier
        - partidaDTO: PartidaDTO
        --
        + actualizar(partida: PartidaDTO): void
        + actualizarMesa(): void
        + mostrarCarta(carta: CartaDTO): void
        + mostrarPuntuaciones(): void
    }

    class PanelJugador {
        - cartas: List<CartaDTO>
        - puntuacion: int
        --
        + mostrarCartas(cartas: List<CartaDTO>): void
        + actualizarPuntuacion(puntuacion: int): void
    }

    class PanelCrupier {
        - cartas: List<CartaDTO>
        - puntuacion: int
        --
        + mostrarCartas(cartas: List<CartaDTO>): void
        + actualizarPuntuacion(puntuacion: int): void
    }

    class PanelApuestas {
        - apuestaSeleccionada: double
        - saldoDisponible: double
        --
        + seleccionarApuesta(monto: double): void
        + apostarTodo(): void
        + mostrarSaldo(saldo: double): void
        + habilitarAcciones(): void
    }

    class PanelHistorial {
        - registros: List<HistorialDTO>
        --
        + mostrarHistorial(registros: List<HistorialDTO>): void
        + actualizarHistorial(): void
    }

    class PanelReglas {
        --
        + mostrarReglas(): void
        + mostrarPagos(): void
        + mostrarPuntuaciones(): void
    }

    class DialogoResultado {
        - resultado: Resultado
        - puntos: double
        --
        + mostrarResultado(resultado: Resultado): void
        + mostrarPuntos(puntos: double): void
    }
}

' =====================================================
' 12. MAIN
' =====================================================

class Main {
    {static} + main(args: String[]): void
}

' =====================================================
' RELACIONES DEL MODELO
' =====================================================

Usuario "1" -- "0..*" Partida : participa
Partida "1" *-- "1" Mazo : contiene
Partida "1" *-- "1" Mano : mano del crupier
Partida "1" *-- "1..*" ManoJugador : manos del jugador
Partida "1" --> "1" Estado : estado actual

Mazo "1" *-- "0..*" Carta : contiene
Mano "1" *-- "0..*" Carta : contiene
ManoJugador --|> Mano

ManoJugador "1" *-- "1" Apuesta : posee
ManoJugador --> Resultado
Carta --> Palo
Carta --> ValorCarta

HistorialPartida --> Resultado
HistorialPartida --> TipoMovimiento

' =====================================================
' RELACIONES FACTORY METHOD
' =====================================================

CartaFactory <|-- CartaFactoryEstandar
MazoFactory --> CartaFactory : utiliza
CartaFactory ..> Carta : crea
CartaFactory ..> Palo
CartaFactory ..> ValorCarta
MazoFactory ..> Mazo : construye

' =====================================================
' RELACIONES STATE
' =====================================================

Estado <|.. EstadoInicial
Estado <|.. EstadoTurnoJugador
Estado <|.. EstadoTurnoCrupier
Estado <|.. EstadoFinalizado

EstadoInicial ..> Partida
EstadoTurnoJugador ..> Partida
EstadoTurnoCrupier ..> Partida
EstadoFinalizado ..> Partida

' =====================================================
' RELACIONES STRATEGY
' =====================================================

EstrategiaCrupier <|.. EstrategiaClasica
JuegoService --> EstrategiaCrupier : utiliza
EstrategiaCrupier ..> Mano

' =====================================================
' RELACIONES OBSERVER
' =====================================================

Sujeto <|.. JuegoService
Observador <|.. PanelMesa

JuegoService "1" o-- "0..*" Observador : notifica
JuegoService ..> PartidaDTO : publica
PanelMesa ..> PartidaDTO : recibe

' =====================================================
' RELACIONES SERVICE
' =====================================================

JuegoService --> ApuestaService
JuegoService --> PuntuacionService
JuegoService --> UsuarioService
JuegoService --> MazoFactory

UsuarioService --> UsuarioDAO
UsuarioService ..> UsuarioDTO
UsuarioService ..> Validador

ApuestaService --> UsuarioDAO
ApuestaService --> PartidaDAO
ApuestaService --> MovimientoPuntosDAO
ApuestaService --> ConexionBD

ApuestaService ..> Apuesta
ApuestaService ..> Partida
ApuestaService ..> Usuario
ApuestaService ..> Resultado
ApuestaService ..> TipoMovimiento

HistorialService --> PartidaDAO
HistorialService ..> HistorialDTO
HistorialService ..> HistorialPartida

PuntuacionService ..> Mano
PuntuacionService ..> ManoJugador
PuntuacionService ..> Resultado

' =====================================================
' RELACIONES DAO Y DATABASE
' =====================================================

UsuarioDAO --> ConexionBD
PartidaDAO --> ConexionBD
MovimientoPuntosDAO --> ConexionBD

UsuarioDAO ..> Usuario
PartidaDAO ..> HistorialPartida
PartidaDAO ..> HistorialDTO
MovimientoPuntosDAO ..> TipoMovimiento

' =====================================================
' RELACIONES CONTROLLER
' =====================================================

JuegoController --> JuegoService
UsuarioController --> UsuarioService
ApuestaController --> ApuestaService
HistorialController --> HistorialService

JuegoController ..> PartidaDTO
UsuarioController ..> UsuarioDTO
ApuestaController ..> ApuestaDTO
HistorialController ..> HistorialDTO

' =====================================================
' RELACIONES VIEW
' =====================================================

VentanaPrincipal *-- PanelMenu
VentanaPrincipal *-- PanelMesa
VentanaPrincipal *-- PanelApuestas
VentanaPrincipal *-- PanelHistorial
VentanaPrincipal *-- PanelReglas

PanelMesa *-- PanelJugador
PanelMesa *-- PanelCrupier
PanelMesa ..> DialogoResultado
PanelMesa ..> PartidaDTO

PanelJugador ..> CartaDTO
PanelCrupier ..> CartaDTO
PanelApuestas ..> ApuestaDTO
PanelHistorial ..> HistorialDTO
DialogoResultado ..> Resultado

' =====================================================
' DEPENDENCIAS ENTRE PAQUETES
' =====================================================

pController ..> pService : utiliza
pController ..> pDTO : recibe y entrega

pService ..> pModel : coordina reglas
pService ..> pDAO : persistencia
pService ..> pDTO : transferencia
pService ..> pFactory : creación de mazo
pService ..> pStrategy : estrategia del crupier
pService ..> pState : estados de partida
pService ..> pDatabase : transacciones

pDAO ..> pModel : entidades
pDAO ..> pDTO : consultas
pDAO ..> pDatabase : conexión

pFactory ..> pModel : crea objetos
pState ..> pModel : controla partida
pStrategy ..> pModel : evalúa manos

pView ..> pDTO : visualiza información
pView ..> pService : observación
pView ..> pController : acciones del usuario

pModel ..> pState : estado actual

Main ..> pController : inicializa
Main ..> pService : configura dependencias
Main ..> pDAO : configura persistencia
Main ..> pDatabase : conexión
Main ..> pView : inicia interfaz

@enduml
