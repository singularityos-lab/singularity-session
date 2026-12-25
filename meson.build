project('singularity-session', version: '0.2.0', meson_version: '>= 0.61.0')

libexecdir = get_option('prefix') / get_option('libexecdir')

session_conf = configuration_data()
session_conf.set('LIBEXECDIR', libexecdir)
configure_file(
  input: 'config/session.conf.in',
  output: 'session.conf',
  configuration: session_conf,
  install: true,
  install_dir: get_option('datadir') / 'singularity',
)

if get_option('binary')
  foundation = find_program('foundation')
  custom_target(
    'singularity-session',
    output: 'singularity-session',
    command: [foundation, 'build', meson.project_source_root(), '-o', '@OUTPUT@'],
    build_by_default: true,
    build_always_stale: true,
    install: true,
    install_dir: get_option('bindir'),
  )
  test('session', foundation,
    args: ['test', meson.project_source_root()],
    timeout: 900)
endif

foreach name : ['singularity-labwc-session', 'singularity-desktop-session', 'singularity-shortcut']
  install_symlink(name,
    pointing_to: 'singularity-session',
    install_dir: get_option('bindir'))
endforeach

install_data(
  'config/labwc/rc.xml',
  'config/labwc/themerc',
  install_dir: get_option('datadir') / 'singularity' / 'labwc',
)

if get_option('binary')
  install_data(
    'scripts/migrate-labwc-rc.py',
    install_dir: get_option('datadir') / 'singularity' / 'labwc',
    install_mode: 'rwxr-xr-x',
  )
endif

systemd_dep = dependency('systemd', required: false)
if systemd_dep.found()
  systemd_user_unit_dir = systemd_dep.get_variable(pkgconfig: 'systemduserunitdir')
else
  systemd_user_unit_dir = get_option('prefix') / 'lib' / 'systemd' / 'user'
endif

install_data(
  'config/systemd-user/singularity-session.target',
  install_dir: systemd_user_unit_dir,
)

install_data(
  'data/singularity.desktop',
  install_dir: get_option('datadir') / 'wayland-sessions',
)

if get_option('login-screen')
  login_conf = configuration_data()
  login_conf.set('BINDIR', get_option('prefix') / get_option('bindir'))
  login_conf.set('DATADIR', get_option('prefix') / get_option('datadir'))
  configure_file(
    input: 'config/login/greetd.toml.in',
    output: 'greetd.toml',
    configuration: login_conf,
    install_dir: get_option('datadir') / 'singularity',
  )
  configure_file(
    input: 'config/login/singularity-greeter.service.in',
    output: 'singularity-greeter.service',
    configuration: login_conf,
    install_dir: get_option('prefix') / 'lib' / 'systemd' / 'system',
  )
  install_data('config/login/singularity-greeter.pam',
    rename: 'singularity-greeter',
    install_dir: get_option('sysconfdir') / 'pam.d')
  install_data('config/login/sysusers.conf',
    rename: 'singularity-greeter.conf',
    install_dir: get_option('prefix') / 'lib' / 'sysusers.d')
  install_data('config/login/tmpfiles.conf',
    rename: 'singularity-greeter.conf',
    install_dir: get_option('prefix') / 'lib' / 'tmpfiles.d')
endif
