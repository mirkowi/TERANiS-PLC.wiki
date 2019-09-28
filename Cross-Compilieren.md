Beim Cross Compilieren wird die Binärdatei auf dem Entwicklungssystem (hier unter Windows) übersetzt.
Das geht schneller, als das Compilieren auf dem Zielsystem wenn das Zielsystem eine schwächere CPU hat.
Manchmal kann oder will man auch keinen Compiler auf dem Zielsystem installieren oder den Quellcode dort platzieren.

Die Einrichtung muss einmalig durchgeführt werden und besteht aus mehreren Schritten.
Hier am Beispiel für den Raspberry-Pi:

## 1. Toolchain installieren

Eine für den Raspberry passende Toolchain kann man hier finden: https://gnutoolchains.com/raspberry/
(Ich habe raspberry-gcc6.3.0-r5.exe verwendet.)

## 2. CMake installieren

CMake für Windows findet man hier: https://cmake.org/download/

## Konfigurationsdatei für CMake anlegen

Eine Datei mit Namen pi.cmake mit folgenden Inhalt anlegen:

    SET(TOOLCHAIN C:/SysGCC/raspberry)
    SET(CMAKE_SYSTEM_NAME Linux)
    SET(CMAKE_SYSTEM_VERSION 1)
    # specify make program
    SET(CMAKE_MAKE_PROGRAM ${TOOLCHAIN}/bin/make.exe)
    # specify the cross compiler
    SET(CMAKE_C_COMPILER ${TOOLCHAIN}/bin/arm-linux-gnueabihf-gcc.exe)
    SET(CMAKE_CXX_COMPILER ${TOOLCHAIN}/bin/arm-linux-gnueabihf-g++.exe)
    SET(CMAKE_ASM_COMPILER ${TOOLCHAIN}/bin/arm-linux-gnueabihf-gcc.exe)
    # search for programs in the build host directories
    SET(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
    # for libraries and headers in the target directories
    SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
    SET(CMAKE_SYSTEM_PROCESSOR arm)`

Der Pfad in der ersten Zeile muss ggf. angepasst werden.

## 3. CMake ausführen

    "C:\Program Files\CMake\bin\cmake.exe" -DCMAKE_TOOLCHAIN_FILE="pi.cmake" .\TERANiS-PLC -G"MinGW Makefiles"

Die Ausgabe muss dann in etwa so aussehen:

    -- The C compiler identification is GNU 6.3.0
    -- The CXX compiler identification is GNU 6.3.0
    -- Check for working C compiler: C:/SysGCC/raspberry/bin/arm-linux-gnueabihf-gcc.exe
    -- Check for working C compiler: C:/SysGCC/raspberry/bin/arm-linux-gnueabihf-gcc.exe -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Check for working CXX compiler: C:/SysGCC/raspberry/bin/arm-linux-gnueabihf-g++.exe
    -- Check for working CXX compiler: C:/SysGCC/raspberry/bin/arm-linux-gnueabihf-g++.exe -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Configuring done
    -- Generating done
    -- Build files have been written to: C:/daten/plc

## 4. Make ausführen

Dieser Schritt wird immer dann wiederholt, wenn im Code Änderungen durchgeführt wurden. z.B. von TERANiS.

    C:/SysGCC/raspberry/bin/make

Die Ausgabe sieht etwa so aus:

    Scanning dependencies of target TERANiS_PLC
    [  7%] Building CXX object CMakeFiles/TERANiS_PLC.dir/main.cpp.o
    [ 15%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/MModbusTCPServer.cpp.o
    [ 23%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/MRegExp.cpp.o
    [ 30%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/MSocket.cpp.o
    [ 38%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/TCPSocket.cpp.o
    [ 46%] Building CXX object CMakeFiles/TERANiS_PLC.dir/teranis.cpp.o
    [ 53%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/TCPServer.cpp.o
    [ 61%] Building CXX object CMakeFiles/TERANiS_PLC.dir/modbus/TCPClient.cpp.o
    [ 69%] Building CXX object CMakeFiles/TERANiS_PLC.dir/Plc.cpp.o
    [ 76%] Building CXX object CMakeFiles/TERANiS_PLC.dir/PlcTask.cpp.o
    [ 84%] Building CXX object CMakeFiles/TERANiS_PLC.dir/PlcIo.cpp.o
    [ 92%] Building CXX object CMakeFiles/TERANiS_PLC.dir/PlcIoRevPi.cpp.o
    [100%] Linking CXX executable TERANiS_PLC
    [100%] Built target TERANiS_PLC

Die übersetzte Datei kann nun zum Raspberry übertragen werden z.B. mit pscp und dort gestartet werden. 