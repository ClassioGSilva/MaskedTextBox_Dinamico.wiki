Dando Erro

Class
Public Function validarDocumento() As String
            txtDocumento.Clear()
            If cmbTipoPessoa.Text = "Juridica" Then
                txtDocumento.Mask = "99,999,999/9999-99"
            Else
                txtDocumento.Mask = "999,999,999-99"
            End If

            Return True
        End Function

----------------------------------------------------------------------------

Form
obs>gravar

Dim c As Class1

c.Id = CInt(txtCodigo.Text)
        c.TipoPessoa = cmbTipoPessoa.Text
        c.Email = txtEmail.Text
        c.Documento = txtDocumento.Text

        c.gravar()
