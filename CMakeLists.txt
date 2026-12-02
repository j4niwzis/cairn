cmake_minimum_required(VERSION 4.3.4 FATAL_ERROR)

# cairn: an IRC client library, as C++26 modules -- over a transport of the
# caller's, with the control flow the caller's.
include(${CMAKE_CURRENT_LIST_DIR}/cmake/import-std.cmake)
set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_EXTENSIONS OFF)

project(cairn VERSION 0.1 LANGUAGES CXX)

option(CAIRN_TESTS "Build the tests" ${PROJECT_IS_TOP_LEVEL})
option(CAIRN_BENCHMARKS "Build the benchmarks" OFF)

if(NOT COMMAND cme_find_package)
  set(CME_WITHOUT_PROVIDER ON)
  include(${CMAKE_CURRENT_LIST_DIR}/cmake/get_cme.cmake)
endif()

# splice: the variant cairn's errors, casemappings and messages are held
# in, and the visiting. The family's step count, so that all of them share
# one std.
set(SPLICE_CONSTEXPR_STEPS 100000000 CACHE STRING
  "clang's -fconstexpr-steps for splice, as cairn and its family set it")
cme_declare_port(NAME splice PROVIDES splice
  GITHUB_REPOSITORY j4niwzis/splice
  GIT_TAG 6a070665884b39cac2b209d7c14dd91b34d994c6
  LICENSE GPL-3.0-only
  TARGETS splice)
cme_options(splice "SPLICE_TESTS OFF")
cme_find_package(splice REQUIRED)

# alef (optional): Unicode for CASEMAPPING=rfc7613 -- the PRECIS
# UsernameCaseMapped profile -- in cairn.precis. Only its precis component
# and what that imports are built.
option(CAIRN_UNICODE "Build cairn.precis on alef, for CASEMAPPING=rfc7613" OFF)
if(CAIRN_UNICODE)
  cme_declare_port(NAME alef PROVIDES alef
    GITHUB_REPOSITORY j4niwzis/alef
    GIT_TAG a5c4e1849ac4bb2df7fda9aedc2a705a719794ea
    LICENSE AGPL-3.0-only
    TARGETS alef)
  cme_find_package(alef REQUIRED COMPONENTS precis)
endif()

set(CAIRN_CONSTEXPR_STEPS 100000000 CACHE STRING
  "clang's -fconstexpr-steps for cairn and what imports it, as its family sets it")

# One library, its modules in one file set.
add_library(cairn)
target_sources(cairn PUBLIC FILE_SET CXX_MODULES BASE_DIRS src
  FILES src/line.cc src/grammar.cc src/read.cc src/casemap.cc src/isupport.cc src/messages.cc src/numerics.cc src/crypto.cc src/sasl.cc src/client.cc src/session.cc src/channels.cc src/format.cc src/outgoing.cc src/text.cc src/cairn.cc)
target_compile_features(cairn PUBLIC cxx_std_26)
target_link_libraries(cairn PUBLIC splice)
if(CAIRN_UNICODE)
  target_sources(cairn PUBLIC FILE_SET CXX_MODULES BASE_DIRS src FILES src/precis.cc)
  target_link_libraries(cairn PUBLIC alef)
endif()
# Its constexpr flags, with the old constant interpreter alef needs.
set(cairn_constexpr_flags
  "$<$<COMPILE_LANG_AND_ID:CXX,Clang,AppleClang>:-fconstexpr-steps=${CAIRN_CONSTEXPR_STEPS}>"
  "$<$<AND:$<COMPILE_LANG_AND_ID:CXX,Clang>,$<VERSION_GREATER_EQUAL:$<CXX_COMPILER_VERSION>,23>>:-fno-experimental-new-constant-interpreter>")
target_compile_options(cairn PUBLIC ${cairn_constexpr_flags})
# The same flags put on its dependencies, in place of their own -- found
# built here or installed -- so that whatever links it takes one set, its
# own; said again in its installed package (EXTRA), for a consumer that finds
# it there.
set(cairn_constexpr_on [=[
foreach(dependency IN ITEMS @deps@)
  if(TARGET ${dependency})
    get_target_property(aliased ${dependency} ALIASED_TARGET)
    if(aliased)
      set(dependency ${aliased})
    endif()
    get_target_property(options ${dependency} INTERFACE_COMPILE_OPTIONS)
    if(NOT options)
      set(options "")
    endif()
    list(FILTER options EXCLUDE REGEX "constexpr-steps|new-constant-interpreter")
    list(APPEND options @flags@)
    set_target_properties(${dependency} PROPERTIES INTERFACE_COMPILE_OPTIONS "${options}")
  endif()
endforeach()
]=])
set(deps "alef alef_precis alef_idna splice")
set(flags "")
foreach(flag IN LISTS cairn_constexpr_flags)
  string(APPEND flags " \"${flag}\"")
endforeach()
string(CONFIGURE "${cairn_constexpr_on}" cairn_constexpr_on @ONLY)
cmake_language(EVAL CODE "${cairn_constexpr_on}")
add_library(cairn::cairn ALIAS cairn)

# ---- What this library is, said by the library; and installing it ----
#
# A consumer writes find_package(cairn) and this says the rest: where it
# comes from, what it needs, and what it produces -- installed beside the
# library by cmake-everywhere, under share/cmake-everywhere/ports, so that a
# prefix that has cairn describes it too.
if(COMMAND cme_declare_port)
  set(cairn_depends splice)
  if(CAIRN_UNICODE)
    list(APPEND cairn_depends "alef[precis]")
  endif()
  cme_declare_port(
    NAME cairn
    PROVIDES cairn
    VERSION ${PROJECT_VERSION}
    GITHUB_REPOSITORY j4niwzis/cairn
    GIT_TAG main
    LICENSE AGPL-3.0-only
    DEPENDS ${cairn_depends}
    TARGETS cairn::cairn)
endif()
# The library, its module interface units -- a consumer compiles its own
# binary interfaces from them -- and a package: find_package(cairn) on a
# machine that has it installed finds it there, as cairn::cairn and cairn,
# and what it needs again from the ports it came from. It had none: built
# once and installed, it was not there for what needed it, which built it
# again from source.
option(CAIRN_INSTALL "Install cairn and its CMake package" ${PROJECT_IS_TOP_LEVEL})
if(CAIRN_INSTALL)
  cme_install_package(cairn EXTRA "${cairn_constexpr_on}")
endif()


# The tests: googletest's, as a module, from cmake-everywhere, as mux's are.
# The static_asserts in them are checked while they compile; the TESTs run.
if(CAIRN_TESTS)
  enable_testing()
  cme_declare_port(NAME googletest-modules PROVIDES GTest
    GITHUB_REPOSITORY j4niwzis/googletest-modules
    GIT_TAG 706920f1d230f0316d271466d8885735be3e300e
    LICENSE BSD-3-Clause
    SYSTEM NEVER
    TARGETS gtest_main)
  cme_options(googletest-modules
    "BUILD_GMOCK OFF" "INSTALL_GTEST OFF" "gtest_build_modules ON"
    "gtest_build_tests OFF" "gtest_build_samples OFF")
  cme_find_package(GTest REQUIRED)
  # googletest-modules sets C++23 outright; this build is C++26, and CMake
  # stops at two std modules in one build. Its targets are built as C++26.
  foreach(target IN ITEMS gtest gtest_main)
    if(TARGET ${target})
      get_target_property(aliased ${target} ALIASED_TARGET)
      if(aliased)
        set(target ${aliased})
      endif()
      set_target_properties(${target} PROPERTIES CXX_STANDARD 26 CXX_STANDARD_REQUIRED ON)
    endif()
  endforeach()
  if(TARGET GTest::gtest_main)
    set(cairn_gtest GTest::gtest_main)
  else()
    set(cairn_gtest gtest_main)
  endif()
  set(cairn_tests line messages client channels format outgoing text parser join session allocations)
  # Against a real server (CI runs Ergo): CAIRN_LIVE_SERVER, host:port.
  option(CAIRN_LIVE_TESTS "Test against a running IRC server" OFF)
  if(CAIRN_LIVE_TESTS)
    list(APPEND cairn_tests live)
  endif()
  if(CAIRN_UNICODE)
    list(APPEND cairn_tests precis)
  endif()
  foreach(name IN LISTS cairn_tests)
    add_executable(cairn-${name}-test test/${name}_test.cc)
    target_link_libraries(cairn-${name}-test PRIVATE cairn ${cairn_gtest})
    add_test(NAME ${name} COMMAND cairn-${name}-test)
  endforeach()
endif()

# libFuzzer over the parser (fuzz/parse_fuzz.cc): clang's -fsanitize=fuzzer.
option(CAIRN_FUZZ "Build the parser's fuzzer" OFF)
if(CAIRN_FUZZ)
  add_executable(cairn-parse-fuzz fuzz/parse_fuzz.cc)
  target_link_libraries(cairn-parse-fuzz PRIVATE cairn)
  target_compile_options(cairn-parse-fuzz PRIVATE -fsanitize=fuzzer,address,undefined)
  target_link_options(cairn-parse-fuzz PRIVATE -fsanitize=fuzzer,address,undefined)
  # The distribution's libFuzzer is built on libstdc++ (its own, in std::__cxx11,
  # apart from libc++'s std::__1): linked beside it. The distribution's linker
  # drops a library nothing needed yet (--as-needed): so libstdc++ is kept
  # whether needed yet or not. And named by its file: clang with
  # -stdlib=libc++ takes -lstdc++ for "the C++ library" and links libc++ in
  # its place, twice -- libFuzzer's 800 references to libstdc++ were left
  # undefined.
  target_link_options(cairn-parse-fuzz PRIVATE LINKER:--no-as-needed)
  target_link_libraries(cairn-parse-fuzz PRIVATE -l:libstdc++.so.6)
endif()

# How fast each grammar reads lines (benchmarks/parse_benchmark.cc).
if(CAIRN_BENCHMARKS)
  add_executable(cairn-parse-benchmark benchmarks/parse_benchmark.cc)
  target_link_libraries(cairn-parse-benchmark PRIVATE cairn)
endif()
