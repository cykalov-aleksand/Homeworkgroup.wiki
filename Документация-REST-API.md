openapi: 3.0.1
servers:
  - url: http://localhost:8081
    description: Generated server url
tags:
  - name: 'Контроллер Rule '
    description: >-
      Предназначен для работы с рекомендациями по определенному продукту и
      выводу статистики
  - name: 'Контроллер SuggestionsForClient '
    description: Предназначен для работы с данными определенного клиента
  - name: 'Контроллер Cache '
    description: Предназначен для очистки кеша и вывода информации по сервису
  - name: 'Контроллер Dinamic '
    description: >-
      Предназначен для работы с предлагаемыми продуктами (вывод информации,
      удаление, добавление)
paths:
  /management/clear-caches:
    post:
      tags:
        - 'Контроллер Cache '
      summary: Производим полную очистку кеша
      operationId: clearAllCaches
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: string
  /dinamic:
    post:
      tags:
        - 'Контроллер Dinamic '
      summary: Принимаем POST запрос на добавление продукта, он же на изменение совета
      operationId: addProduct
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DynamicRecord'
        required: true
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/Dinamic'
  /rule/stats:
    get:
      tags:
        - 'Контроллер Rule '
      summary: Отображаем статистику использования динамических правил
      operationId: listStaticCount
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Statistic'
  /rule/allRule:
    get:
      tags:
        - 'Контроллер Rule '
      summary: Отображаем имеющиеся советы по продукту с заданным id
      operationId: adviceAll
      parameters:
        - name: ID продукта
          in: query
          description: продукт
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Rule'
  /recommendation/{user_Id}:
    get:
      tags:
        - 'Контроллер SuggestionsForClient '
      summary: Вводим id клиента
      operationId: getRecommendations
      parameters:
        - name: user_Id
          in: path
          description: клиента
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/OutputData'
  /recommendation/username/{userName}:
    get:
      tags:
        - 'Контроллер SuggestionsForClient '
      summary: Вводим username клиента для динамического анализа
      operationId: listLastFirstName
      parameters:
        - name: userName
          in: path
          description: клиента
          required: true
          schema:
            type: string
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/UserParameters'
  /recommendation/dynamic/{user_Id}:
    get:
      tags:
        - 'Контроллер SuggestionsForClient '
      summary: Вводим id клиента для динамического анализа
      operationId: getRecommendationsDinamic
      parameters:
        - name: user_Id
          in: path
          description: клиента
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/OutputData'
  /management/info:
    get:
      tags:
        - 'Контроллер Cache '
      summary: Отображаем информацию по сервису
      operationId: changeServiceInfo
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/InfoBuild'
  /dinamic/all:
    get:
      tags:
        - 'Контроллер Dinamic '
      summary: Отображаем имеющиеся продукты
      operationId: adviceAll_1
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Dinamic'
  /rule/delete:
    delete:
      tags:
        - 'Контроллер Rule '
      summary: >-
        Проводим удаление рекомендаций с id совета из продукта по заданному id
        продукта
      operationId: deleteRule
      parameters:
        - name: ID продукт
          in: query
          description: продукт
          required: true
          schema:
            type: integer
            format: int64
        - name: ID совет
          in: query
          description: совет
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: string
  /dinamic/{id}:
    delete:
      tags:
        - 'Контроллер Dinamic '
      summary: Проводим удаление рекомендаций по заданному id продукта
      operationId: deleteRule_1
      parameters:
        - name: id
          in: path
          description: удаляемого продукта
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
components:
  schemas:
    DynamicRecord:
      type: object
      properties:
        product_name:
          type: string
        product_id:
          type: string
        product_text:
          type: string
        rule:
          type: array
          description: Описание условия при которых продукт может быть предложен клиенту
          items:
            $ref: '#/components/schemas/Rule'
      description: >-
        Модель с характеристиками предлагаемого продукта получаемая с JSON
        запроса
    Rule:
      type: object
      properties:
        id:
          type: integer
          format: int64
        query:
          type: string
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
        statistic:
          $ref: '#/components/schemas/Statistic'
      description: Модель описание условия при которых продукт может быть предложен клиенту
    Statistic:
      type: object
      properties:
        count:
          type: integer
          format: int32
        rule_id:
          type: integer
          format: int64
      description: Модель анализа данных по статистике использования данного совета
    Dinamic:
      type: object
      properties:
        id:
          type: integer
          format: int64
        productId:
          type: string
        productName:
          type: string
        productText:
          type: string
        rule:
          type: array
          description: Описание условия при которых продукт может быть предложен клиенту
          items:
            $ref: '#/components/schemas/Rule'
      description: >-
        Модель с характеристиками предлагаемого продукта, поля которого
        приведены к виду пригодному для дальнейшей обработки в приложении
    OutputData:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        text:
          type: string
      description: >-
        Модель определяющая в каком виде будет представлена информация по
        предлагаемому продукту
    UserParameters:
      type: object
      properties:
        id:
          type: string
          format: uuid
        firstName:
          type: string
        lastName:
          type: string
      description: >-
        Модель данных клиента представляемая внешнему пользователю, полученных 
        с базы данных
    InfoBuild:
      type: object
      properties:
        name:
          type: string
        version:
          type: string
      description: Модель выдачи данных о системе внешнему пользователю
