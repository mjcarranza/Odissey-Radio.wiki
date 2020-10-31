Se implementaron algoritmos para la lectura de los archivos CSV obteniendo de ello información necesaria para manipular lo que sucede cuando el usuario elige una opción u otra. Lo mencionado se puede visualizar en el siguiente fragmento del código:
```cpp
        // Opening csv file
        ifstream genresFile("/home/mario/Escritorio/fma_metadata/artists.csv");
        // Reading csv file
        if (genresFile.is_open()) {
            while (getline(genresFile, genres)) {
                libs->add(genres);
            }
            genresFile.close();
        }
        // If the csv File is not open.
        else cout << "Unable to open file";
```

Se implemetó un algoritmo que nos permitió mostrar en la interfaz gráfica las referencias a los artistas como etiquetas, con las que luego el usuario interactuará para visualizar cada canción asociada al artista seleccionado como se muestra a continuación:
```cpp
        // Creating a new layout for the library scroll area
        for (int j=1; j<libs->getLen() ; j++) {
            // Filling out the song`s name column
            gLabel = new QLabel(libs->get(j).data());
            gLabel->setCursor(Qt::PointingHandCursor);
            gLabel->setStyleSheet("background-color: white; border: 1px inset grey; min-height: 30px;");
            libLayout->addWidget(gLabel);
            Artists[j-1] = libs->get(j).data();
            string r = libs->get(j).data();
        }
        // Loading the labels to the UI
        ui->scrollAreaWidgetContents->setLayout(libLayout);
```

Se creó un algoritmo para permitir que al momento de ser seleccionado un artista de la librería, se sepa cuál es dicho artista y sea posible visualizar todas las canciones asociadas al mismo, ésto se logró haciendo uso de una lista enlazada para guardar cada artista y una vez seleccionado alguno en la interfaz gráfica se busca según su posición en dicha lista, y finalmente se buscan las canciones  asociadas al artista y sus características como duración y género musical dentro del archivo CSV correspondiente para añadirlo todo en forma de filas dentro de una tabla. El algoritmo implementado se muestra a continuación:
```cpp
// Loading song`s data to the UI
for (int i=0; i<artistList->getLen() ; i++) {

    if (selectedArtist == artistList->get(i).data()){

        // Filling out the song`s name column
        QString InsertingData1 = artistList->get(i+1).data();
        ui->SongTable->insertRow(ui->SongTable->rowCount()); // Add row
        ui->SongTable->setItem(ui->SongTable->rowCount()-2,0, new QTableWidgetItem(InsertingData1)); // Add data
    }
}
```