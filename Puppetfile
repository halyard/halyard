forge 'https://forgeapi.puppetlabs.com'

ORG = 'halyard'
DEV_PATH = "~#{ENV['SUDO_USER']}/src/#{ORG}/puppet-%s"

def hmod(name, version = nil, params = {})
  org = params[:org] || ORG
  repo = params[:repo] || "#{org}-#{name}"
  params[:path] ||= File.expand_path(DEV_PATH % name) if params[:dev]
  return mod(repo, path: params[:path]) if params[:path]
  mod repo, version
end

def pmod(name, version)
  hmod(name, version, org: 'puppetlabs')
end

hmod 'acme', '0.0.67'
hmod 'backup', '0.0.64'
hmod 'bulldozer', '0.0.16'
hmod 'configvault', '0.0.71'
hmod 'console', '0.0.43'
hmod 'cultivator', '0.0.42'
hmod 'disks', '0.0.60'
hmod 'docker', '0.0.71'
hmod 'ecowitt', '0.0.23'
hmod 'frameproxy', '0.0.37'
hmod 'fleet', '0.0.26'
hmod 'garmin', '0.0.26'
hmod 'goat', '0.0.52'
hmod 'govee', '0.0.25'
hmod 'grafana', '0.0.76'
hmod 'homeassistant', '0.0.48'
hmod 'hostname', '0.1.48'
hmod 'influxdb', '0.0.54'
hmod 'iptables', '0.0.45'
hmod 'keyboard', '0.0.43'
hmod 'kiosk', '0.0.83'
hmod 'kvm', '0.0.64'
hmod 'loki', '0.0.81'
hmod 'maybe', '0.0.24'
hmod 'mqtt', '0.0.24'
hmod 'network', '0.1.64'
hmod 'nginx', '0.0.64'
hmod 'ntp', '0.0.42'
hmod 'openssh', '0.0.62'
hmod 'policybot', '0.0.20'
hmod 'prometheus', '0.0.76'
hmod 'sdr', '0.0.51'
hmod 'serverless', '0.2.51'
hmod 'simplefin', '0.0.24'
hmod 'slackmastodon', '0.0.47'
hmod 'smb', '0.0.41'
hmod 'stocks', '0.0.23'
hmod 'sysctl', '0.0.23'
hmod 'unpoller', '0.0.50'
hmod 'updates', '0.0.46'
hmod 'ups', '0.0.42'
hmod 'wh31e', '0.0.51'
hmod 'wireguard', '0.0.64'
hmod 'zwave', '0.0.44'

pmod 'apt', '9.1.0'
pmod 'firewall', '6.0.0'
pmod 'mount_core', '1.2.0'
pmod 'stdlib', '9.2.0'
pmod 'vcsrepo', '6.1.0'
