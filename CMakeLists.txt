cmake_minimum_required(VERSION 3.20)

# ---------------------------------------------------------------------------
# Configuration knobs.  Drive everything from the command line, e.g.:
#
#   cmake -B build -G "Visual Studio 17 2022" -A x64 ^
#         -DNAME=my-reflector -DMSGENV=MQTT -DTRANSPORT=asio -DROLE=client
#   cmake --build build --config Debug
#
# Output is  <NAME>.exe  and the VS project/solution are named <NAME> too.
# ---------------------------------------------------------------------------
set(NAME      "reflector" CACHE STRING "project + output (.exe) name")
set(MSGENV    "MQTT"      CACHE STRING "message environment:  MQTT | sdbus | NSDNC")
set(TRANSPORT "asio"      CACHE STRING "transport library:    asio | ws")
set(ROLE      "client"    CACHE STRING "role:                 client | server")

project(${NAME} CXX)

# ---- external dependency locations (per-machine; override with -D...) ----
set(VCPKG_ROOT "C:/Users/dev/vcpkg.git/installed/x64-windows" CACHE PATH "vcpkg installed tree")
set(MOSQUITTO  "C:/Program Files/mosquitto"                   CACHE PATH "mosquitto install root")

message(STATUS "reflector: NAME=${NAME}  MSGENV=${MSGENV}  TRANSPORT=${TRANSPORT}  ROLE=${ROLE}")

# map the TRANSPORT + ROLE knobs to the corresponding unit stem (the supported builds, spelled out).
if (TRANSPORT STREQUAL "ws")
    if (NOT ROLE STREQUAL "server")
        message(FATAL_ERROR "TRANSPORT=ws supports ROLE=server only; cpp-ws.git has no client unit")
    endif()
    set(TRANSPORT_UNIT "ws_broadcast_server")
elseif (ROLE STREQUAL "server")
    set(TRANSPORT_UNIT "asio_broadcast_server")
else()
    set(TRANSPORT_UNIT "asio_tcp_client")
endif()

# the on-wire protocol this reflector's transport speaks -- the MessagingEnv touch filter serves only
# participants of THIS protocol. It is a property of the chosen TRANSPORT, so it is derived here and
# injected into the source as BUILD_PROTOCOL1 + BUILD_PROTOCOL2: two accepted wire spellings of the
# SAME protocol (equal when there is only one). PROTOCOL1 is the canonical spelling.
# The framing is a property of the TRANSPORT too: ws frames its own messages, asio TCP needs l4end.
if (TRANSPORT STREQUAL "ws")
    set(PROTOCOL1 "ipsme+ws")   # WebSocket (RFC 6455), one message per TEXT frame
    set(PROTOCOL2 "ws")         # bare spelling, also served
    set(FRAMING_SOURCES "")
else()
    set(PROTOCOL1 "ipsme+tcp+l4end")  # asio TCP + l4end framing
    set(PROTOCOL2 "tcp+l4end")        # pre-"ipsme+" spelling, also served
    set(FRAMING_SOURCES cpp-l4end-framing.git/l4end-framing.cpp)
endif()

# ---- sources : the two swappable picks are interpolated from the knobs ----
add_executable(${NAME}
    main.cpp
    cpp-msgenv-${MSGENV}.git/IPSME_MsgEnv.cpp            # MSGENV:    MQTT | sdbus | NSDNC
    cpp-${TRANSPORT}.git/${TRANSPORT_UNIT}.cpp           # TRANSPORT+ROLE: asio_tcp_client | asio_broadcast_server | ws_broadcast_server
    ${FRAMING_SOURCES}
    cpp-msg_cache-dedup.git/msg_cache-dedup.cpp
    cpp-json-msg.git/json_msg+ack.cpp
)

set_target_properties(${NAME} PROPERTIES OUTPUT_NAME "${NAME}")
target_compile_features(${NAME} PRIVATE cxx_std_20)

# identity + the chosen pieces, exposed to the source as string macros
target_compile_definitions(${NAME} PRIVATE
    BUILD_NAME="${NAME}"
    BUILD_TRANSPORT="${TRANSPORT}"
    BUILD_MSGENV="${MSGENV}"
    BUILD_PROTOCOL1="${PROTOCOL1}"
    BUILD_PROTOCOL2="${PROTOCOL2}")

# expose the role to the source as ROLE_SERVER / ROLE_CLIENT
string(TOUPPER "${ROLE}" ROLE_UC)
target_compile_definitions(${NAME} PRIVATE ROLE_${ROLE_UC})

# expose the transport to the source as TRANSPORT_ASIO / TRANSPORT_WS
string(TOUPPER "${TRANSPORT}" TRANSPORT_UC)
target_compile_definitions(${NAME} PRIVATE TRANSPORT_${TRANSPORT_UC})

# websocketpp is header-only (its asio dependency comes from the per-platform branch below)
if (TRANSPORT STREQUAL "ws")
    target_include_directories(${NAME} PRIVATE websocketpp.git)
endif()

# project-local include dirs (portable across platforms)
target_include_directories(${NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    cpp-msgenv-${MSGENV}.git
    cpp-msg_cache-dedup.git
    cpp-l4end-framing.git
    cpp-asio.git
)

# ---------------------------------------------------------------------------
# Platform-specific dependencies.
#
# The sources are portable: the Windows-isms (<windows.h>, <rpc.h>, MSVC pragmas)
# sit behind #ifdef _WIN32, with the POSIX paths proven by the Linux Docker build.
# Each branch below supplies the per-OS deps.
# ---------------------------------------------------------------------------
if (WIN32)
    target_compile_definitions(${NAME} PRIVATE _CRT_SECURE_NO_WARNINGS _WIN32_WINNT=0x0A00)
    target_include_directories(${NAME} PRIVATE "${VCPKG_ROOT}/include" "${MOSQUITTO}/devel")
    target_link_directories(${NAME} PRIVATE "${MOSQUITTO}/devel" "${VCPKG_ROOT}/lib")
    target_link_libraries(${NAME} PRIVATE mosquitto rpcrt4 nlohmann_json_schema_validator)

    # copy mosquitto runtime DLLs next to the exe (like the vcxproj post-build)
    file(GLOB MOSQ_DLLS "${MOSQUITTO}/*.dll")
    add_custom_command(TARGET ${NAME} POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different ${MOSQ_DLLS} "$<TARGET_FILE_DIR:${NAME}>"
        VERBATIM)

elseif (APPLE)
    # macOS build (this variant: MSGENV=NSDNC). The MsgEnv is the CF distributed-notification
    # center -- a system framework, so unlike MQTT there is no broker library to link at all.
    # The validator links STATIC out of build/deps (a brew dylib would leave the installed
    # agent with a broken /opt/homebrew dependency -- the dvi pattern); asio headers sit there
    # too. Pass -DCMAKE_PREFIX_PATH=build/deps (see reflector-gen-MQTT--asio-client's Makefile
    # darwin section for the build/deps recipes).
    # uuid_generate(3) lives in libSystem, so unlike Linux there is no libuuid to link.
    if (NOT MSGENV STREQUAL "NSDNC")
        message(FATAL_ERROR "APPLE branch is wired for MSGENV=NSDNC only; for MQTT-on-mac see reflector-gen-MQTT--asio-client (host mosquitto install)")
    endif()
    find_package(Threads REQUIRED)
    find_package(nlohmann_json_schema_validator REQUIRED)   # build/deps, tag 2.3.0

    # standalone asio (no Boost); enable the POSIX SIGINT/SIGTERM handler in main.cpp
    target_compile_definitions(${NAME} PRIVATE ASIO_STANDALONE POSIX_SIGNAL)

    # header-only asio via CMAKE_PREFIX_PATH (build/deps)
    find_path(ASIO_INCLUDE_DIR asio.hpp REQUIRED)
    target_include_directories(${NAME} PRIVATE ${ASIO_INCLUDE_DIR})

    target_link_libraries(${NAME} PRIVATE
        Threads::Threads
        "-framework CoreFoundation"
        nlohmann_json_schema_validator::validator)

elseif (UNIX)
    # Linux (Docker) build. Dependencies come from distro packages plus
    # json-schema-validator built from source (not packaged in Debian):
    #   libasio-dev  libmosquitto-dev  nlohmann-json3-dev  uuid-dev
    find_package(Threads REQUIRED)
    find_package(nlohmann_json_schema_validator REQUIRED)

    # standalone asio (no Boost); enable the POSIX SIGINT/SIGTERM handler in main.cpp
    target_compile_definitions(${NAME} PRIVATE ASIO_STANDALONE POSIX_SIGNAL)

    # message-env library is conditional on the selected MSGENV
    if (MSGENV STREQUAL "sdbus")
        set(MSGENV_LIB systemd)        # libsystemd (sd-bus); do NOT link mosquitto
    else()
        set(MSGENV_LIB mosquitto)
    endif()

    target_link_libraries(${NAME} PRIVATE
        Threads::Threads
        ${MSGENV_LIB}
        uuid
        nlohmann_json_schema_validator)

endif()
