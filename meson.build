project('singularity-session', version: '0.1.0', meson_version: '>= 0.59.0')

# The desktop-session launcher needs to know where the polkit agent actually
# landed. get_option('libexecdir') is relative to the prefix by default but
# packagers are free to override it, so resolve it for real instead of having
# the launcher assume "$PREFIX/libexec" at runtime.
libexecdir = get_option('prefix') / get_option('libexecdir')

if get_option('launchers')
  session_conf = configuration_data()
  session_conf.set('LIBEXECDIR', libexecdir)

  configure_file(
    input: 'src/singularity-desktop-session.in',
    output: 'singularity-desktop-session',
    configuration: session_conf,
    install: true,
    install_dir: get_option('bindir'),
    install_mode: 'rwxr-xr-x',
  )
endif

# systemd's user-unit search path does not follow our --prefix, so a
# prefix-relative install dir lands where systemd never looks. Fall back to
# one only when systemd.pc isn't available to ask (e.g. a minimal sysroot).
systemd_dep = dependency('systemd', required: false)
if systemd_dep.found()
  systemd_user_unit_dir = systemd_dep.get_variable(pkgconfig: 'systemduserunitdir')
else
  systemd_user_unit_dir = get_option('prefix') / 'lib' / 'systemd' / 'user'
endif

if get_option('launchers')
  install_data(
    'src/singularity-labwc-session',
    install_dir: get_option('bindir'),
    install_mode: 'rwxr-xr-x',
  )
endif

install_data(
  'config/labwc/rc.xml',
  'config/labwc/themerc',
  install_dir: get_option('datadir') / 'singularity' / 'labwc',
)

if get_option('launchers')
  install_data(
    'scripts/migrate-labwc-rc.py',
    install_dir: get_option('datadir') / 'singularity' / 'labwc',
    install_mode: 'rwxr-xr-x',
  )
endif

if get_option('launchers')
  session_test_bash = find_program('bash')
  test('session-safe-mode', session_test_bash,
    args: files('tests/session_safe_mode_test.sh'),
    # The launcher under test is generated, so point the test at the configured
    # copy in the build dir rather than at a source file that no longer exists.
    env: {
      'SINGULARITY_TEST_DESKTOP_SESSION':
        meson.current_build_dir() / 'singularity-desktop-session',
    })
  test('session-target-lifecycle', session_test_bash,
    args: files('tests/session_target_lifecycle_test.sh'),
    env: {
      'SINGULARITY_TEST_DESKTOP_SESSION':
        meson.current_build_dir() / 'singularity-desktop-session',
    })
  test('session-helpers', session_test_bash,
    args: files('tests/session_helpers_test.sh'),
    timeout: 60,
    env: {
      'SINGULARITY_TEST_DESKTOP_SESSION':
        meson.current_build_dir() / 'singularity-desktop-session',
    })
endif

# graphical-session.target sets RefuseManualStart, so it can only be reached
# via a unit that BindsTo= it. This target is that unit.
install_data(
  'config/systemd-user/singularity-session.target',
  install_dir: systemd_user_unit_dir,
)
