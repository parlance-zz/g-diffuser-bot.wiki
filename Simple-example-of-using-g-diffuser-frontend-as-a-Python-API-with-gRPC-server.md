`import extensions.g_diffuser_lib as gdl`
 
`parser = gdl.get_args_parser()`
`args = parser.parse_args()`
`gdl.start_grpc_server(args)`
 
`args.prompt = "greg rutkowski in space"`
`my_samples = gdl.get_samples(args)`