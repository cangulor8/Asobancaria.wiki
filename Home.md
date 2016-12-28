*Esta libreria require la libreria FileHelpers (http://www.filehelpers.net/)*

Para utilizar el lector de archivos de asobancaria 2001, simplemente llamas al metodo Leer:

    var res = Lector.Leer(path);

#El metodo devuelve:

##Encabezado Archivo
    [FieldFixedLength(2)]
    public int TipoRegistro;

    [FieldFixedLength(10)]
    public string NitEmpresaFacturadora;

    [FieldFixedLength(8)]
    public DateTime FechaDelRecaudo;

    [FieldFixedLength(3)]
    public int CodigoEntidadFinancieraRecaudadora;

    [FieldFixedLength(17)]
    public int NumeroDeCuenta;

    [FieldFixedLength(8)]
    public DateTime FechaDelArchivo;

    [FieldFixedLength(4)]
    public string HoraDeGrabacionDelArchivo;

    [FieldFixedLength(1)]
    public string ModificadorDeArchivo;

    [FieldFixedLength(2)]
    public int TipoDeCuenta;
    
    [FieldFixedLength(107)]
    [FieldOptional]
    public string Reservado;

