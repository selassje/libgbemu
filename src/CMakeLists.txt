set(MODULES ${CMAKE_CURRENT_LIST_DIR}/../modules)

add_library(libgbemu STATIC)

target_sources(
  libgbemu
  PUBLIC FILE_SET
         public_modules
         TYPE
         CXX_MODULES
         BASE_DIRS
         ${MODULES}
         FILES
         ${MODULES}/gbemu.cppm
         ${MODULES}/apu.cppm
         ${MODULES}/cpu.cppm
         ${MODULES}/mmu.cppm
         ${MODULES}/mappers.cppm
         ${MODULES}/ppu.cppm
         ${MODULES}/boot_rom.cppm
         ${MODULES}/regs.cppm
         ${MODULES}/hardware_mode.cppm
         ${MODULES}/hard_assert.cppm
         ${MODULES}/serialization.cppm)

if(MSVC)
  # MSBuild's real build infers /interface per module-interface file from
  # FILE_SET CXX_MODULES, but VS IntelliSense's own design-time build
  # reconstruction drops it, misdiagnosing every `export` here as C3378 ("can be
  # exported only from a module interface unit"). Force it explicitly so
  # IntelliSense's command line matches the real one.
  set_source_files_properties(
    ${MODULES}/gbemu.cppm
    ${MODULES}/apu.cppm
    ${MODULES}/cpu.cppm
    ${MODULES}/mmu.cppm
    ${MODULES}/mappers.cppm
    ${MODULES}/ppu.cppm
    ${MODULES}/boot_rom.cppm
    ${MODULES}/regs.cppm
    ${MODULES}/hardware_mode.cppm
    ${MODULES}/hard_assert.cppm
    ${MODULES}/serialization.cppm
    PROPERTIES COMPILE_OPTIONS /interface)
endif()

target_sources(
  libgbemu
  PRIVATE ${CMAKE_CURRENT_LIST_DIR}/gbemu.cpp
          ${CMAKE_CURRENT_LIST_DIR}/apu.cpp
          ${CMAKE_CURRENT_LIST_DIR}/cpu.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mmu.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/mapper.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/rom_only.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/mbc1.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/mbc2.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/mbc3.cpp
          ${CMAKE_CURRENT_LIST_DIR}/mappers/mbc5.cpp
          ${CMAKE_CURRENT_LIST_DIR}/ppu.cpp
          ${CMAKE_CURRENT_LIST_DIR}/boot_rom.cpp
          ${CMAKE_CURRENT_LIST_DIR}/hard_assert.cpp
          ${CMAKE_CURRENT_LIST_DIR}/serialization.cpp)

setup_compiler_warnings(libgbemu)
setup_clang_tidy(libgbemu)
setup_msvc_analysis(libgbemu)
setup_coverage_report_flags(libgbemu)
setup_sanitizers(libgbemu)
setup_std_lib(libgbemu)
setup_tests_flags(libgbemu)
setup_lto(libgbemu)
