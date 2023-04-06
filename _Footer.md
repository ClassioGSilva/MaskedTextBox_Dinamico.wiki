Dando Erro

Public Function validarDocumento() As String
            txtDocumento.Clear()
            If cmbTipoPessoa.Text = "Juridica" Then
                txtDocumento.Mask = "99,999,999/9999-99"
            Else
                txtDocumento.Mask = "999,999,999-99"
            End If

            Return True
        End Function