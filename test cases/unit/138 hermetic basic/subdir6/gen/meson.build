configs = files('base.conf')
drv = get_option('driver')
foreach item : [
  [drv == 'a', 'drv_a', 'a.conf'],
  [drv == 'b', 'drv_b', 'b.conf'],
]
  if item[0]
    configs += files(meson.project_source_root() / 'subdir6' / item[1] / item[2])
  endif
endforeach

custom_target(
  'multiconfig_out.h',
  input: ['gen.py'] + configs,
  output: 'multiconfig_out.h',
  command: [py, '@INPUT@', '@OUTPUT@'],
)
