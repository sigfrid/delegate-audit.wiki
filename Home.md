r = Role.new(name: 'user')
r.activities << Activity.first
a = Audited.new(r)Welcome to the delegate-audit wiki!
