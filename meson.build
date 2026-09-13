# SPDX-License-Identifier: MIT
#
# Copyright (c) 2026, Oracle and/or its affiliates.
#
# Permission is hereby granted, free of charge, to any person obtaining a
# copy of this software and associated documentation files (the "Software"),
# to deal in the Software without restriction, including without limitation
# the rights to use, copy, modify, merge, publish, distribute, sublicense,
# and/or sell copies of the Software, and to permit persons to whom the
# Software is furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice (including the next
# paragraph) shall be included in all copies or substantial portions of the
# Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
# THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
# FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
# DEALINGS IN THE SOFTWARE.
#

project(
  'libpthread-stubs',
  'c',
  version: '0.5',
  license: 'X11',
  license_files: 'COPYING',
  meson_version: '>= 1.1.0',
)

cc = meson.get_compiler('c')

# Check if the following functions have stubs.
# See the README for specifics about the list.
funclist = [
  'pthread_condattr_destroy',
  'pthread_condattr_init',
  'pthread_cond_broadcast',
  'pthread_cond_destroy',
  'pthread_cond_init',
  'pthread_cond_signal',
  'pthread_cond_timedwait',
  'pthread_cond_wait',
  'pthread_equal',
  'pthread_exit',
  'pthread_mutex_destroy',
  'pthread_mutex_init',
  'pthread_mutex_lock',
  'pthread_mutex_unlock',
  'pthread_self',
]
have_stubs = true
foreach f: funclist
  has_func = cc.has_function(f, prefix: '#include <pthread.h>')
  if not has_func
    have_stubs = false
  endif
endforeach

if have_stubs == true
  pkg_config_cflags = ''
  pkg_config_libs = ''
else
  # See the README why '-pthread' is deemed sufficient.
  pkg_config_cflags = '-pthread'
  pkg_config_libs = '-pthread'
endif

conf = configuration_data({
  'PACKAGE_VERSION': meson.project_version(),
  'PKG_CONFIG_CFLAGS': pkg_config_cflags,
  'PKG_CONFIG_LIBS': pkg_config_libs,
})

configure_file(
  output: 'pthread-stubs.pc',
  input: 'pthread-stubs.pc.in',
  install: true,
  install_dir: get_option('libdir') / 'pkgconfig',
  configuration: conf,
)
