
# Lua

## Описание API функций взаимодействия с автопилотом.

Сон

~~~ lua
sleep(seconds) -- останавливает выполнение скрипта на заданное время, допустимы дробные значения аргумента.
~~~

Добавление событий автопилоту

~~~ lua
ap.push(Event) -- добавить событие автопилоту, Event - номер или название (например, Ev.COPTER_LANDED).
~~~

Полет в (локальную) точку

~~~ lua
-- для полёта, используя GPS
ap.goToPoint({latitude=600859810, longitude=304206500,altitude=50000}) -- возможно изменится название аргументов для локальных координат(marvelmind).

-- для полёта, используя локальную систему координат
ap.goToLocalPoint({x=..., y=..., z=...})

-- x, y, z — координаты точки. Измеряются в миллиметрах.
-- pointId — идентификатор точки. Не используется в текущей версии, необходим для получения при полёте по гладкой траектории.

-- Пример
ap.goToLocalPoint({x=1000, y=1000, z=500})

~~~

Установить рысканье

~~~ lua
ap.updateYaw(seconds, angle)

-- seconds — секунды, пока коптер находится в ожидании команд с пульта/НСУ (скорее всего, в ближайших релизах этот параметр будет убран)
-- ВНИМАНИЕ! сейчас параметр seconds умножается на 1000 и передаётся автопилоту, как integer. Разумно указывать seconds как 0.001 для почти автоматического полёта.
-- angle   — угол в радианах. Находится в полуинтервале [0; 2*pi), однако (?) не ломается, если дать угол больше.
~~~

RGB светодиоды

~~~ lua
-- Конструктор
Ledbar.new(Count) -- создать новый Ledbar с заданным количеством светодиодов.

-- Методы
leds:set(i, {r=red, g=green, b=blue}) -- установить цвет на конкретный светодиод.
-- i - номер светодиода. С 0 по 3 на плате, далее последовательно по подключенным модулям.
-- red/green/blue - параметр интенсивности цвета в интервале от [0;1]

-- Пример
-- К коптеру дополнительно подключен модуль с магнитом, на котором 4 RGB светодиода.
local leds = Ledbar.new(8)
for i = 0, 3, 1 do
    leds:set(i, {r=1, g=0, b=0})
end

for i = 4, 7, 1 do
    leds:set(i, {r=0, g=0.5, b=0})
end
-- В результате выполнения светодиоды на коптере горят красным, светодиоды на модуле с магнитом — синим
~~~

GPIO

~~~ lua
Gpio.new(Port, Pin, Mode) -- создать GPIO на порту с настройками
-- Port - Gpio.A; Gpio.B; ... Gpio.E;
-- Pin - 
-- Mode - Gpio.INPUT, Gpio.Output, Gpio.ALTFU
-- Пример
local pin_name = Gpio.new(Gpio.A, 1, Gpio.OUTPUT)
pin_name:read() -- получить значение
pin_name:set() -- установить значение 1
pin_name:reset() -- установить значение 0 
pin_name:write(value) -- становить значение True/False
pin_name:setFunction(num) -- задать номер альтернативной функции
~~~

UART

~~~ lua
Uart.new(num, rate, parity, stopBits) -- создать Uart
-- num - Номер UART;
-- rate - Скорость
-- parity - Uart.PARITY_NONE, Uart.PARITY_EVEN, Uart.PARITY_ODD
-- stopBits - Uart.ONE_STOP, Uart.TWO_STOP
-- Пример
local uart = Uart.new(1, 115200, Uart.PARITY_NONE, Uart.ONE_STOP)
uart:read(size) -- прочитать size байт
uart:write(data, size) -- записать данные(data) длинной(size)
uart:bytesToRead() -- количество данных доступных для чтения
uart:setBaudRate(rate) -- установить скорость uart 
~~~

SPI

~~~ lua
Spi.new(num, rate, seq, mode) -- создать Spi
-- num - Номер Spi;
-- rate - Скорость
-- seq - Spi.MSB, Spi.LSB, Spi.MSB_16, Spi.LSB_16
-- mode - Spi.MODE0, Spi.MODE1, Spi.MODE2, Spi.MODE3
-- Пример
local spi = Spi.new(2, 1000000 , Spi.MSB, Spi.MODE0)
spi:read(size) -- прочитать size байт
spi:write(data, size) -- записать данные(data) длинной(size)
spi:exchange(data, size) -- записать данные(data) длинной(size) и прочитать size
~~~

## Получение данных от автопилота.

Для получение данных от автопилота необходимо создать объекты соответствующих типов.

Lps - представляет информацию от датчиков положения в пространстве. В качестве аргументов обязательно передавать LpsState

~~~ lua
local lps = Lps.new("LpsState")
pos = lps:retrieve()
-- pos = { "position" = { 0, 0, 0 }, "velocity" = { 0, 0, 0 }, "yaw" = 0 } возвращаемые данные.
~~~

AccelGyro - Данные с акселерометра и гироскопа.
В качестве аргументов обязательно передавать AccelGyroData

~~~ lua
local ag = AccelGyro.new("AccelGyroData")
-- ag:retrieve() возвражает таблицу { ax, ay, az, gx, gy, gz } -- ax, ay, az данные акселерометра gx, gy, gz Данные угловых скоростей.
ax, ay, az, gx, gy, gz = table.unpack(ag:retrieve())

~~~

Orientation - Данные положения.
В качестве аргументов обязательно передавать Orientation

~~~ lua
local orientation = Orientation.new("Orientation")
-- orientation:retrieve() возвражает таблицу { roll, pitch, azimuth }
roll, pitch, azimuth =  table.unpack(orientation:retrieve())

~~~


tof - Данные c датчиков растояния.
В качестве аргументов обязательно передавать Range

~~~ lua
local tof = Tof.new("Range")
-- range = tof:retrieve() возвражает таблицу { n1, n2, n3, n4 } данные с датчиков 
range = tof:retrieve()
range[1] -- данные с датчика номер 1 (данные с датчика платы - адаптера)
range[2] -- данные с датчика номер 2
-- range[n] -- данные с датчика номер n
При превышении расстояния выдается значение 8192
~~~

Event'ы (события) представляются константами с префиксом "Ev."

~~~ lua
Ev.MCE_PREFLIGHT
ap.push(Ev.MCE_PREFLIGHT)
~~~

Доступны следующие события, отправляемые автопилоту:

| Название | Значение | Описание |
|---|---|---|
| MCE_PREFLIGHT | 61 | Запустить двигатели и провести подготовку |
| ENGINES_DISARM | 38 | Отключить двигатели |
| MCE_LANDING | 69 | Отправить на посадку |
| --устаревшие-- | -- | -- |
| ENGINES_ARM | 39 | Завести двигатели |

Доступны следующие события, приходящие от автопилота:

| Название | Значение | Описание |
|---|---|---|
| ALTITUDE_REACHED | 41 | Коптер достиг заданной высоты |
| POINT_REACHED | 33 | Коптер достиг точки |
| POINT_DECELERATION | 34 | Коптер начал тормозить при подлёте к точке |
| ENGINES_STARTED | 48 | Моторы запущены |
| COPTER_LANDED | 15 | Коптер совершил посадку |
| BATTERY_LOW | 24 | Низкое напряжение аккумулятора, переходит в режим посадки |
| CONTROL_FAIL | 52 | Сработала защита |

Описание необходимых служебных функций скрипта

~~~ lua
function callback(event) -- Вызывается когда приходят события от автопилота.
end

function loop() -- вызывается заново, каждый раз(бесконечный цикл). Не использовать большие циклы внутри.
end
~~~

## Пример скрипта.

~~~ lua
local points = {
    {latitude=600879810, longitude=304206300, altitude=150000},
    {latitude=600860910, longitude=304206300, altitude=50000},
    {latitude=600849910, longitude=304216500, altitude=150000},
    {latitude=600859810, longitude=304206500, altitude=50000},
}

local curr_point = 1

local function nextPoint()
    print("points "..#points.." curr_point "..curr_point)
    if(#points > curr_point) then
        print("Go to point "..curr_point)
        ap.goToPoint(points[curr_point])
        curr_point = curr_point + 1
    end
end

function callback(event)
    print(event)
    if(event == Ev.ALTITUDE_REACHED) then
        nextPoint()
    end
    if(event == Ev.POINT_REACHED) then
        nextPoint()
    end
end

function loop()
end


ap.push(Ev.MCE_PREFLIGHT)
sleep(1)
ap.push(Ev.MCE_TAKEOFF)
~~~

## Описание пинов разъемов модулей

Пины МК АП на Pioneer_Base_v.1.0-v.1.1, выведенные на внешние разъемы:

| Разъем X1 (пин МК) | Функция | Описание |
|---|---|---|
| 1 | Питание 5В (только с АКБ) | Максимум 2А |
| 2 | Питание 3.3В | Максимум 2А |
| 3 (PA12) | USART1_RTS |  |
| 4 (PA11) | USART1_CTS, TIM1_CH4  | Module_OpenMV |
| 5 (PA10) | USART1_RX, TIM1_CH3 | Module_GPS, Module_USNav |
| 6 (PA9) | USART1_TX, TIM1_CH2 | Module_GPS, Module_USNav |
| 7 (PA15) | SPI3_NSS, TIM2_CH1 | Module_GPS, Module_OpenMV |
| 8 (PC10) | SPI3_SCK | Module_GPS, Module_OpenMV |
| 9 (PC11) | SPI3_MISO | Module_GPS, Module_OpenMV |
| 10 (PB5) | SPI3_MOSI, TIM3_CH2 | Module_GPS, Module_OpenMV |
| 11 | Земля |  |
| 12 | Земля |  |

| Разъем X2 (пин МК) | Функция | Описание |
|---|---|---|
| 1 | Питание 5В (только с АКБ) | Максимум 2А |
| 2 | Питание 3.3В | Максимум 2А |
| 3 (PC2) | ADCx_IN12 |  |
| 4 (PC3) | ADCx_IN13  |  |
| 5 (PA1) | ADCx_IN1, TIM2_CH2, TIM5_CH2 | Module_Cargo (упр. магнитом) |
| 6 (PB7) | I2C1_SDA, TIM4_CH2 | Module_ToF, Module_OpenMV |
| 7 (PB6) | I2C1_SCL, TIM4_CH1 | Module_ToF, Module_OpenMV |
| 8 (PA0)| DATA WS2812B | Уровень 5В. Module_LED |
| 9 | Земля |  |
| 10 | Земля |  |

Для Pioneer_Base_v.1.2:

| Разъем X2 (пин МК) | Функция | Описание |
|---|---|---|
| 3 (PA0) | USART4_TX, ADCx_IN0, TIM2_CH1, TIM5_CH1 | Module_OpenMV |
| 4 (PA1) | USART4_RX, ADCx_IN1, TIM2_CH2, TIM5_CH2 | Module_OpenMV |
| 5 (PС3) | ADCx_IN13, SPI2_MOSI | Module_Cargo (упр. магнитом)|
| 8 (PC12)| DATA WS2812B | Уровень 5В. Module_LED |