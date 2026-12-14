project(
  'supracommit',
  'vala',
  meson_version : '>= 1.0.0',
  version : '2.2',
)

conf_data = configuration_data()
conf_data.set('version', meson.project_version())

dependencies = [
  dependency('glib-2.0'),
  dependency('gobject-2.0'),
  dependency('BrainLib', static: true),
]

config_vala_file = configure_file(input : 'Config.vala.in', output : 'Config.vala', configuration : conf_data)

sources = []
subdir('src')

executable(
  'supracommit',
  sources,
  config_vala_file,
  dependencies : dependencies,
  c_args: '-w',
  install : true,
)

subdir('completion')

if get_option('suprapack') == true
  info_file = configure_file(input : 'info.in', output : 'info', configuration : conf_data)

  install_data(info_file, install_dir: '.')
else
  meson.add_install_script('data/post_install')
endif
